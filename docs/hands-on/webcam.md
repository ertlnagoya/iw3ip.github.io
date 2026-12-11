# USB カメラでポイ捨てを検知する (OpenCV)

HUSKYLENS2 がなくても、USB ウェブカメラと OpenCV [1] だけで `person_detected` / `possible_littering` イベントを作れます。

> **やること**: USB カメラ画像から人物・ポイ捨て検知をしてイベントファイルを生成
>
> **前提**: [事前準備 (ツールのインストール)](../setup/prerequisites.md) と [最短起動 (スタックを動かす)](../setup/quickstart.md)
>
> **起動しておくもの**: [最短起動 (スタックを動かす)](../setup/quickstart.md) のスタック (特に `mediator-owner`)。1.1 の publisher は止めておきます (最短起動の IPFS とポート 8080 が重なるため)
>
> **使うもの**: PC + USB ウェブカメラ
>
> **所要時間**: 約 30 分

!!! note "このページの位置付け"
    - Part 1 の 1.2 です ([ハンズオン](index.md#12-デバイスからデータを取る))。1.2 の 3 ページのうち、どれか 1 つを選べば十分です。
    - 画面下の「次へ」は、同じグループの別の選択肢を指します。進む先は、このページの「次に進む」に従ってください。
    - このページの「Phase 1」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: [最短起動 (スタックを動かす)](../setup/quickstart.md)
    - 次のページ: [ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 (マーケットプレイスで売買)

## 目的

USB ウェブカメラの画像から人物とポイ捨ての可能性を検知し、イベントファイルを生成します。出力されたファイルは、`mediator-owner` が商品としてマーケットに登録します。


次の図は、検知結果が商品として登録されるまでの流れです。

```mermaid
flowchart TB
  subgraph OFF["PC の中 (オフチェーン)"]
    direction LR
    DEV["USB ウェブカメラ<br>または mock"]
    BR["webcam_litter_bridge.py<br>(webcam-bridge)"]
    FILE["イベントファイル<br>401_webcam_event_*.txt<br>(raw_data/output)"]
    MO["mediator-owner"]
  end
  subgraph ON["ブロックチェーン (オンチェーン)"]
    direction LR
    MC["商品のコントラクト<br>(Merchandise)"]
    MK["マーケット<br>(IoTMarket)"]
  end
  UI["iot-market-ui<br>localhost:5173/merchandise/#lt;アドレス#gt;"]
  DEV -->|"画像"| BR
  BR -->|"1 件のイベントを<br>1 ファイルに書き出す"| FILE
  FILE -->|"新しいファイルを見つける"| MO
  MO -->|"作成する<br>(価格、ファイルのハッシュ)"| MC
  MO -->|"商品のアドレスを登録する"| MK
  MC -.->|"商品ページに表示"| UI
```

チェーンに書かれるのは、価格やファイルのハッシュなどの商品の情報です。イベントファイルそのものは `mediator-owner` の手元に残り、購入されたあとで買い手に渡ります (1.3 で扱います)。

## このページで分かること

- USBウェブカメラだけで Phase 1 のイベント生成を試す方法
- `person_detected` と `possible_littering` をどのように使い分けるか
- 生成されたイベントファイルのどこを見ればよいか

## つまずきやすい点

- カメラのインデックスや占有状況で最初に失敗しやすい
- 照明や画角でヒューリスティックの出力が大きく変わる
- 検知が動いていても `mediator-owner` 側まで届いていないことがある

## 必要な環境

- USBウェブカメラ、または mock 実行環境がある
- `webcam-bridge` が利用できる
- 出力先のフォルダ `mediator-owner/raw_data/output` がある (無ければ手順の中で作ります)
- 実機モードでは、PCからカメラデバイスが認識されている
- Python 3 が使える（webcam モードでは `ultralytics` と `opencv-python` も必要。教材リポジトリのトップで仮想環境 (venv) を作り、その中に入れます (`cd ~/program/Blockchain_IoT_Marketplace && python3 -m venv .venv && source .venv/bin/activate && pip install ultralytics "opencv-python<5"`)。新しく開いたターミナルでは `source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate` を先に実行します。macOS では `pip` コマンドが無かったり、Homebrew の Python では venv の外で `pip install` するとエラーになったりするためです）

## 演習用プログラム

- [問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/webcam_littering_mock/problem_program.py)
- [解答用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/webcam_littering_mock/answer_program.py)
- [演習説明](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/webcam_littering_mock/README.md)

この演習では、USBウェブカメラの mock 出力として `possible_littering` イベントファイルを生成します。  
問題用プログラムでは、イベントの最小構造と、`camera_id`・`confidence`・`event_type` の意味を確認できます。

## 最短ルート

最初は次の 4 手順で十分です。

1. `mock` モードで `webcam_litter_bridge.py` を起動する
2. `*_webcam_event_*.txt` が生成されることを確認する
3. ファイルの中身 (イベントの種類と確からしさ) を確認する
4. `mediator-owner` のターミナルに `Product deployed` と表示されることを確認する

その後の分岐:

- まずパイプラインだけ確認したい場合: `mock` モードで十分です
- 実機のカメラ検知まで見たい場合: `webcam` モードへ進みます
- カメラが開けない場合: `camera-index` と占有状況の確認を先に行います

## Phase 1: mock モードでパイプラインを確認する

### 1. mockで最小確認

教材リポジトリの `webcam-bridge` フォルダで実行します (下のコマンドの最初の `cd` で移動します)。mock モードは、カメラの代わりに疑似的なイベントを生成します (追加のパッケージは不要です)。

```bash
cd ~/program/Blockchain_IoT_Marketplace/webcam-bridge
mkdir -p ../mediator-owner/raw_data/output
python3 webcam_litter_bridge.py \
  --mode mock \
  --camera-id 401 \
  --output-dir ../mediator-owner/raw_data/output \
  --flush-seconds 5
```

5 秒ごとに 1 行ずつ、次のように表示されます。止めるときは `Ctrl+C` を押します。

```
[webcam-bridge] mock mode start
[webcam-bridge] wrote ../mediator-owner/raw_data/output/401_webcam_event_1791549330.txt
[webcam-bridge] wrote ../mediator-owner/raw_data/output/401_webcam_event_1791549335.txt
```

出力されたファイルの中身を、別のターミナルで確認します (bridge は動かしたままで構いません)。

```bash
cat ~/program/Blockchain_IoT_Marketplace/mediator-owner/raw_data/output/401_webcam_event_*.txt | head -10
```

```
# Webcam Event Snapshot
camera_id: 401
event_type: possible_littering
event_time_utc: 2026-10-09T12:35:30.906857+00:00
event_score: 0.801
summary: Bottle remained on ground area for long duration
details:
{"event_type": "possible_littering", "event_time_utc": "...", "event_score": 0.801, "summary": "Bottle remained on ground area for long duration", "object": {...}}
```

mock モードは、`possible_littering` と `person_detected` のどちらかをランダムに出力します。`person_detected` のファイルは、`object` の代わりに `person_count` を持つので、最初のファイルが上の例と違っていても問題ありません。1 ファイルが 1 件のイベントです。`event_type` がイベントの種類、`event_score` が確からしさ (`possible_littering` では 0〜1 の値、`person_detected` では検出した人数をそのまま入れた値で、確からしさではありません)、`details` が元になった検知の内容です。

### 商品として登録されることを確認する

[最短起動 (スタックを動かす)](../setup/quickstart.md) の手順で `mediator-owner` が動いていれば、イベントファイルが出力されるたびに、`mediator-owner` のターミナルに次のように表示されます。

```
Product deployed: 0xc6ba8c3233ecf65b761049ef63466945c362edd2 for file 401_webcam_event_1791551565.txt
```

`mediator-owner` は `raw_data/output` を監視していて、新しいイベントファイルを商品としてチェーンに登録します。`0x...` が商品のアドレスです。ブラウザで次の URL を開くと、商品ページが表示されます。

```
http://localhost:5173/merchandise/<表示されたアドレス>
```

この商品を購入して受け取るまでの流れは、[ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 を参照してください。表示されない場合は、教材リポジトリが最新か (`git pull`)、`mediator-owner` を起動し直したかを確認します。

mock でイベントファイルが生成されることを確認できたら、次は USB ウェブカメラ実機で検知を試します。

## Phase 1: 実機 webcam モードで検知を確認する

### 2. 実機（USB webcam）

実機モードでは、物体検出のモデル (YOLO) を使います。[必要な環境](#必要な環境) のとおり venv に `ultralytics` と `opencv-python` を入れておきます。下のコマンドの最初の 2 行で `webcam-bridge` フォルダに移動し、その venv を有効にします。初回の実行時に、モデルのファイル (`yolov8n.pt`、数 MB) が自動でダウンロードされます。

```bash
cd ~/program/Blockchain_IoT_Marketplace/webcam-bridge
source ../.venv/bin/activate
python3 webcam_litter_bridge.py \
  --mode webcam \
  --camera-index 0 \
  --camera-id 401 \
  --output-dir ../mediator-owner/raw_data/output \
  --litter-classes bottle,cup \
  --linger-seconds 8 \
  --person-away-seconds 5
```

### 3. 判定ロジック（簡易）

- 人を検出 → `person_detected`
- `bottle/cup` が一定時間残留し、人が近くにいない → `possible_littering`

次の図は、webcam モードで 2 種類のイベントを出す条件です。

```mermaid
flowchart TB
  CAM["カメラの画像 (1 フレーム)"] --> YOLO["YOLO で物体を検出する"]
  YOLO --> P{"人 (person) が<br>写っているか"}
  P -->|"はい"| PE["person_detected"]
  YOLO --> L{"bottle / cup が<br>8 秒以上同じ場所に<br>残っているか"}
  L -->|"はい"| A{"近くに人がいない<br>時間が 5 秒以上か"}
  A -->|"はい"| LE["possible_littering"]
  L -->|"いいえ"| W["まだ出さない"]
  A -->|"いいえ"| W
  PE --> OUT["イベントファイルに書き出す"]
  LE --> OUT
```

8 秒と 5 秒は、手順 2 のコマンドの `--linger-seconds` と `--person-away-seconds` で指定した値です。 `person_detected` は、前回から 12 秒 (`--person-event-interval` の既定値) 以上経ったときだけ出ます。`possible_littering` は、1 つの物体について 1 回だけ出ます。

### 4. 確認ポイント

- `*_webcam_event_*.txt` が生成される
- ファイルの `event_type` が `person_detected` または `possible_littering` になっている
- `mediator-owner` のターミナルに `Product deployed: 0x... for file 401_webcam_event_...txt` と表示される

## 成功例

- mock モードでイベントファイル生成まで確認できる
- 実機モードで `person_detected` または `possible_littering` が出力される

### 5. 注意

この検知は、学習用の簡易な規則（ヒューリスティック）によるもので、厳密な判定ではありません。

## トラブル時

- 症状: カメラが開けない
  - 確認: 別アプリがカメラを占有していないか
  - 確認: `--camera-index 0` を `1` などに変えて試したか
  - 確認 (macOS): システム設定 → プライバシーとセキュリティ → カメラ で、使っているターミナルのアプリが許可されているか。許可したあとはターミナルを起動し直す (許可が無いと `[webcam-bridge] error: failed to open webcam index=0` と表示される)
- 症状: 期待イベントが出ない
  - 確認: 照明条件や画角が適切か
  - 確認: mock モードでパイプライン自体が動くか
- 症状: イベントファイルが作成されない
  - 確認: `[webcam-bridge] wrote ...` に表示されたパスが `~/program/Blockchain_IoT_Marketplace/mediator-owner/raw_data/output` の下か。`webcam-bridge` フォルダ以外で実行すると、相対パスの `../mediator-owner/...` が別の場所を指す
- 症状: イベントが商品として登録されない (`Product deployed` が表示されない)
  - 確認: `mediator-owner` が起動しているか
  - 確認: 出力先が `mediator-owner/raw_data/output` と一致しているか
  - 確認: 教材リポジトリが最新か (`git pull` の後、`mediator-owner` を起動し直す)

## 次に進む

1.2 は 1 つ選べば十分です。次は [ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 で、出品した商品を購入して受け取ります。

- 1.3 は、[最短起動 (スタックを動かす)](../setup/quickstart.md) のスタック (ターミナル 1〜7) を使います。動かしたままにしておきます。
- 1.3 の手順 1 (出品) では、このページの mock モードでイベントファイルを出力します。
- 1.3 では publisher を使いません。1.1 の publisher は止めたままにします。最短起動の IPFS とポート 8080 が重なるためです。

## 参考文献

[1] OpenCV, "OpenCV," <https://opencv.org/>
