# AI カメラで人物を検知する (HUSKYLENS2)

DFRobot [1] の小型 AI カメラ HUSKYLENS2 [2] からイベントを取り出し、マーケットに出品するまでの一連を試します。

> **やること**: HUSKYLENS2 (または mock) の検知結果からイベントファイルを生成し、商品として登録されることを確認する
>
> **前提**: [事前準備 (ツールのインストール)](../setup/prerequisites.md) と [最短起動 (スタックを動かす)](../setup/quickstart.md)
>
> **起動しておくもの**: [最短起動 (スタックを動かす)](../setup/quickstart.md) のスタック (特に `mediator-owner`)。1.1 の publisher は止めておきます (最短起動の IPFS とポート 8080 が重なるため)
>
> **使うもの**: PC + HUSKYLENS2 (なければ [USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) で代替)
>
> **所要時間**: 約 45 分

!!! note "このページの位置付け"
    - Part 1 の 1.2 です ([ハンズオン](index.md#12-デバイスからデータを取る))。1.2 の 3 ページのうち、どれか 1 つを選べば十分です。
    - 画面下の「次へ」は、同じグループの別の選択肢を指します。進む先は、このページの「次に進む」に従ってください。
    - このページの「Phase 1」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: [最短起動 (スタックを動かす)](../setup/quickstart.md)
    - 次のページ: [ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 (マーケットプレイスで売買)

## 目的

HUSKYLENS2（または mock の入力）の検知結果を数秒ごとにまとめ、イベントファイルとして出力します。出力されたファイルは、`mediator-owner` が商品としてマーケットに登録します。


次の図は、検知結果が商品として登録されるまでの流れです。

```mermaid
flowchart TB
  subgraph OFF["PC の中 (オフチェーン)"]
    direction LR
    DEV["HUSKYLENS2 (serial)<br>または mock"]
    BR["huskylens_bridge.py<br>(sensor-bridge)"]
    FILE["イベントファイル<br>301_huskylens_*.txt<br>(raw_data/output)"]
    MO["mediator-owner"]
  end
  subgraph ON["ブロックチェーン (オンチェーン)"]
    direction LR
    MC["商品のコントラクト<br>(Merchandise)"]
    MK["マーケット<br>(IoTMarket)"]
  end
  UI["iot-market-ui<br>localhost:5173/merchandise/#lt;アドレス#gt;"]
  DEV -->|"検知結果 (1 行ずつ)"| BR
  BR -->|"決めた秒数ごとに<br>まとめて書き出す"| FILE
  FILE -->|"新しいファイルを見つける"| MO
  MO -->|"作成する<br>(価格、ファイルのハッシュ)"| MC
  MO -->|"商品のアドレスを登録する"| MK
  MC -.->|"商品ページに表示"| UI
```

チェーンに書かれるのは、価格やファイルのハッシュなどの商品の情報です。イベントファイルそのものは `mediator-owner` の手元に残り、購入されたあとで買い手に渡ります (1.3 で扱います)。

## このページで分かること

- HUSKYLENS2 の検知結果がどのようにイベントファイルへ変わるか
- `mock` と `serial` のどちらで試すべきか
- 生成されたイベントファイルのどこを見ればよいか

## つまずきやすい点

- シリアルポート名や権限の確認で止まりやすい
- 実機でうまくいかないときは、まず `mock` でパイプラインだけ確認する方が切り分けやすい

## 必要な環境

- HUSKYLENS2 本体、または mock モードでの確認環境がある
- `sensor-bridge` が利用できる
- 出力先のフォルダ `mediator-owner/raw_data/output` がある (無ければ手順の中で作ります)
- シリアル接続時は、PCからデバイスのポート名が見えている
- Python 3 が使える（serial モードでは `pyserial` も必要。教材リポジトリのトップで仮想環境 (venv) を作り、その中に入れます (`cd ~/program/Blockchain_IoT_Marketplace && python3 -m venv .venv && source .venv/bin/activate && pip install pyserial`)。新しく開いたターミナルでは `source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate` を先に実行します。macOS では `pip` コマンドが無かったり、Homebrew の Python では venv の外で `pip install` するとエラーになったりするためです）

## 演習用プログラム

- [問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/huskylens2_mock/problem_program.py)
- [解答用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/huskylens2_mock/answer_program.py)
- [演習説明](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/huskylens2_mock/README.md)

この演習では、`mediator-owner/raw_data/output` に出力する mock イベントファイルを自分で組み立てます。  
問題用プログラムでは `build_event()` を完成させ、HUSKYLENS2 検知イベントの最小 JSON を理解するのが目的です。

## 最短ルート

最初は次の 4 手順で十分です。

1. `mock` モードで `huskylens_bridge.py` を起動する
2. `raw_data/output` にイベントファイルが出ることを確認する
3. ファイルの中身 (検知した対象と件数) を確認する
4. `mediator-owner` のターミナルに `Product deployed` と表示されることを確認する

その後の分岐:

- まずパイプラインだけ確認したい場合: `mock` モードだけで十分です
- 実機接続まで確認したい場合: 次に `serial` モードを試します
- シリアルで止まる場合: 先に [トラブル時](#4-トラブル時) を確認してください

## Phase 1: mock モードでパイプラインを確認する

### 1. mockで最小確認

教材リポジトリの `sensor-bridge` フォルダで実行します (下のコマンドの最初の `cd` で移動します)。mock モードは、機器の代わりに疑似的な検知結果を生成します。

```bash
cd ~/program/Blockchain_IoT_Marketplace/sensor-bridge
mkdir -p ../mediator-owner/raw_data/output
python3 huskylens_bridge.py \
  --mode mock \
  --camera-id 301 \
  --output-dir ../mediator-owner/raw_data/output \
  --flush-interval-sec 8
```

| 引数 | 意味 |
|---|---|
| `--mode` | 入力の種類。`mock` (疑似データ)、`serial` (シリアル接続の実機)、`tcp` |
| `--camera-id` | ファイル名の先頭に付くカメラ ID |
| `--output-dir` | イベントファイルの出力先 |
| `--flush-interval-sec` | 何秒ごとに検知結果をまとめて 1 ファイルにするか |

8 秒ごとに 1 行ずつ、次のように表示されます。止めるときは `Ctrl+C` を押します。

```
[bridge] starting HuskyLens2 bridge
[bridge] mode=mock camera_id=301 output_dir=../mediator-owner/raw_data/output
[bridge] flush_interval_sec=8 min_confidence=0.50
[bridge] batch detections=12 file=../mediator-owner/raw_data/output/301_huskylens_1791549165.txt
[bridge] batch detections=13 file=../mediator-owner/raw_data/output/301_huskylens_1791549173.txt
```

出力されたファイルの中身を、別のターミナルで確認します (bridge は動かしたままで構いません)。

```bash
ls ~/program/Blockchain_IoT_Marketplace/mediator-owner/raw_data/output
cat ~/program/Blockchain_IoT_Marketplace/mediator-owner/raw_data/output/301_huskylens_*.txt | head -20
```

```
# HuskyLens2 Detection Snapshot
camera_id: 301
window_start_utc: 2026-10-09T12:32:37.144510+00:00
window_end_utc: 2026-10-09T12:32:45.178510+00:00
total_detections: 12
unique_labels: 3
top_label: bike
max_confidence: 0.956
labels:
  - bike: 5
  - person: 4
  - car: 3
samples:
  - {"timestamp": "2026-10-09T12:32:38.149827+00:00", "label": "bike", "confidence": 0.6867, "id": "17", "x": 50.54, "y": 461.24, "w": 28.13, "h": 180.54, "source": "mock"}
  ...
```

1 ファイルが、8 秒間の検知結果をまとめた 1 件のイベントです。`labels` は検知した対象ごとの件数、`samples` は個々の検知 (時刻、ラベル、信頼度、画面上の位置と大きさ) です。

### 商品として登録されることを確認する

[最短起動 (スタックを動かす)](../setup/quickstart.md) の手順で `mediator-owner` が動いていれば、イベントファイルが出力されるたびに、`mediator-owner` のターミナルに次のように表示されます。

```
Product deployed: 0x948b3c65b89df0b4894abe91e6d02fe579834f8f for file 301_huskylens_1791551565.txt
```

`mediator-owner` は `raw_data/output` を監視していて、新しいイベントファイルを商品としてチェーンに登録します。`0x...` が商品のアドレスです。ブラウザで次の URL を開くと、商品ページが表示されます。

```
http://localhost:5173/merchandise/<表示されたアドレス>
```

この商品を購入して受け取るまでの流れは、[ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 を参照してください。表示されない場合は、教材リポジトリが最新か (`git pull`)、`mediator-owner` を起動し直したかを確認します。

mock でイベントファイルが生成されることを確認できたら、次は実機の serial 入力を試します。

## Phase 1: 実機 serial モードで同じ流れを試す

### 2. 実機（serial）

`--serial-port` には、HUSKYLENS2 をつないだポートの名前を指定します。macOS では `ls /dev/tty.usb*` で確かめた名前に置き換えます (Linux では `/dev/ttyUSB0` などです)。serial モードは、[必要な環境](#必要な環境) で作った venv (`pyserial` 入り) を有効にして、`sensor-bridge` フォルダで実行します (下のコマンドの最初の 2 行で行います)。

bridge はシリアルから 1 行ずつ読み、次のどちらかの形式の行を検知結果として扱います。

- NDJSON (1 行に 1 つの JSON): `{"label":"person","confidence":0.92,"id":"12","x":120,"y":80,"w":48,"h":60}`
- CSV: `label,id,confidence,x,y,w,h` の順。少なくとも先頭の 3 項目が必要です (例: `person,12,0.92`)

`confidence` が `--min-confidence` (既定 0.5) より小さい行は数えません。HUSKYLENS2 が USB からこの形式の行を出さない場合は、HUSKYLENS2 の結果を読み取ってこの形式で 1 行ずつ送る中継用のスケッチ (Arduino などのマイコン向け) が必要です。

```bash
cd ~/program/Blockchain_IoT_Marketplace/sensor-bridge
source ../.venv/bin/activate
python3 huskylens_bridge.py \
  --mode serial \
  --serial-port /dev/tty.usbserial-XXXX \
  --baudrate 115200 \
  --camera-id 301 \
  --output-dir ../mediator-owner/raw_data/output
```

### 3. 確認ポイント

- `raw_data/output` に `301_huskylens_*.txt` が作成される
- ファイルの `labels` に、検知した対象 (person など) と件数が入っている
- `mediator-owner` のターミナルに `Product deployed: 0x... for file 301_huskylens_...txt` と表示される

## 成功例

- mock モードでもイベントファイルが生成される
- 実機モードでは、検出対象に応じて継続的にイベントが出力される
- 商品ページを開けて、購入操作まで進める

### 4. トラブル時

- 症状: `pyserial` が見つからない
  - 対応: venv を有効にして (`source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate`) `pip install pyserial` を実行し、同じターミナルで実行し直す
- 症状: シリアルポート名が分からない
  - 確認: macOS では `ls /dev/tty.usb*` で `/dev/tty.usbserial-…` や `/dev/tty.usbmodem…` のデバイス名を確認。Linux では `/dev/ttyUSB0` など。OS のデバイスマネージャーでも確認できる
- 症状: `[bridge] error: [Errno 2] could not open port /dev/tty.usbserial-XXXX: [Errno 2] No such file or directory: ...` と表示されてすぐ終わる
  - 原因: `--serial-port` に指定したポートが存在しない (例の `XXXX` をそのまま使った、ケーブルが抜けている、など)
  - 対応: `ls /dev/tty.usb*` で実際のポート名を確かめ、`--serial-port` を書き換えて実行し直す
- 症状: デバイスが読めない
  - 確認: ケーブルが給電専用でなく通信対応か
  - 確認: macOS / Linux の権限やポート名が正しいか
- 症状: イベントファイルが作成されない
  - 確認: `[bridge] batch ... file=` に表示されたパスが `~/program/Blockchain_IoT_Marketplace/mediator-owner/raw_data/output` の下か。`sensor-bridge` フォルダ以外で実行すると、相対パスの `../mediator-owner/...` が別の場所を指す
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

[1] DFRobot, "DFRobot," <https://www.dfrobot.com/>

[2] DFRobot, "HUSKYLENS2," product page, <https://www.dfrobot.com/product-2995.html>
