# AI に渡す前にカメラ画像を守る (ローカルとクラウドの比較)

ウェブカメラで撮った同じ 1 枚を、4 通りの方法で AI に渡し、そのたびに **何が PC の外に出たか** と **AI の説明から何が分かってしまうか** を比べます。クラウドの AI は、受け取ったものをすべて記録する模擬サーバで代用するので、API キーは不要で、データは PC の外に出ません。

> **やること**: 同じ画像を 4 つの構成で AI に渡し、外に出たものと説明の内容を比べる
>
> **前提**: [ローカル VLM でカメラデータを意味づけ](local-vlm-distribution.md) を一度動かしていると理解が早い
>
> **起動しておくもの**: なし。§1 で publisher、ローカルの VLM (Ollama)、模擬のクラウド AI を起動します
>
> **使うもの**: PC + USB ウェブカメラ (無ければ手元の JPEG 画像) + Docker + Python 3
>
> **所要時間**: 約 90〜120 分（初回は VLM のモデル取得に時間がかかります）

!!! note "このページの位置付け"
    - Part 3 の 3.2 です ([ハンズオン](index.md#32-ai-に渡す前にカメラ画像を守る))。
    - 前のページ: [ローカル VLM でカメラデータを意味づけ](local-vlm-distribution.md)
    - 次のページ: [蓄積した VLM の説明文を自然言語で検索する](vlm-caption-search.md)

## 目的

カメラ画像を AI で分析するとき、画像をそのままクラウドに送れば精度は高くなりますが、写っている人の顔、服装、背景の文字まで外に出ます。PC の中で処理すれば何も外に出ませんが、使える AI は小さく、時間もかかります。この演習では、その間の選択肢 (送る前に隠す、文字にしてから送る) も含めた 4 つの構成を実際に動かし、プライバシーと有用性の兼ね合いを自分で測ります。

## このページで分かること

- 画像をクラウドの AI に送ると、何がそのまま外に出るか
- PC の中で顔をぼかしても、外に出てしまう手がかり
- 画像を PC の中で意味データ (人数や領域の種類) に変えてから文字だけを送る方法と、その限界
- IW3IP で共有するデータを、どの段階まで加工してから出すべきか

## 比べる 4 つの構成

```mermaid
flowchart LR
  F["ウェブカメラの画像"] --> A["A. そのまま"] -->|画像| CV["クラウドの VLM<br/>(模擬サーバ)"]
  F --> B["B. ローカルの VLM<br/>(Ollama)"]
  F --> C1["C. PC の中で<br/>顔をぼかす"] -->|ぼかした画像| CV
  F --> D1["D. PC の中で<br/>意味データにする"] -->|文字だけ| CL["クラウドの LLM<br/>(模擬サーバ)"]
```

| 構成 | PC の外に出るもの | 確かめたいこと |
|---|---|---|
| A. 生の画像をクラウドの VLM に送る | 画像そのもの | 基準。写っているものすべてが外に出る |
| B. ローカルの VLM で処理する | 何も出ない | 説明の質と速度がどう変わるか |
| C. PC の中で顔をぼかしてからクラウドの VLM に送る | ぼかした画像 | 顔以外の手がかり (服装、名札、背景の文字) が残るか |
| D. PC の中で意味データにしてから、クラウドの LLM に文字だけ送る | 人数と領域の種類を表すテキスト | 画像を出さずに、どこまで役に立つ判断ができるか |

!!! warning "撮影するときの注意"
    写すのは、撮影に同意した人だけにしてください (自分自身、または印刷した合成の顔画像)。他の人、身分証、個人情報が表示された画面にカメラを向けないでください。この演習のデータは PC の中だけで処理されますが、終わったら [後片付け](#7-後片付け) のとおり削除します。

## 必要な環境 { #前提 }

- Docker が使える
- [最短起動 (スタックを動かす)](../setup/quickstart.md) の IPFS を起動したままの場合は、先に止めておく (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`)。IPFS と publisher がどちらもポート 8080 を使うためです
- Python 3 と OpenCV が使える。教材リポジトリのトップで venv を作って入れます (`cd ~/program/Blockchain_IoT_Marketplace && python3 -m venv .venv && source .venv/bin/activate && pip install "opencv-python<5"`。顔の検出には OpenCV の YuNet を使い、そのモデルは教材リポジトリの `publisher/models/` に入っています)。`answer_program.py` / `problem_program.py` を動かすターミナルでは、`source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate` を先に実行します
- 教材リポジトリが最新 (`git pull`)
- USB ウェブカメラ (無い場合は、手元の JPEG 画像を `--image` で渡します)

対応するファイル (教材リポジトリの `examples/hands_on/privacy_compare/`):

- [mock_cloud_server.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/mock_cloud_server.py) — 模擬のクラウド AI。受け取ったものを `received/` に保存する
- [answer_program.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/answer_program.py) — 4 つの構成を実行する解答用プログラム
- [problem_program.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/problem_program.py) — 2 か所を自分で書く課題用プログラム
- [README.md](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/README.md) — 演習の説明

## 1. 準備

教材リポジトリのトップで実行します。ターミナルを 3 つ使います。

**ターミナル 1: publisher** (構成 D の意味データ化に使います)。`SEMANTIC_ANALYZER_BACKEND=vision` を付けると、OpenCV で顔や文字らしい領域を検出します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
SEMANTIC_ANALYZER_BACKEND=vision docker compose -f infra/docker-compose.yml up --build -d publisher
curl http://localhost:8080/health
```

`up --build` の直後は publisher がまだ起動しきっておらず、`curl: (56) Recv failure: Connection reset by peer` と表示されたり、何も表示されなかったりすることがあります。その場合は数秒待ってから、もう一度実行します。

**ローカルの VLM (Ollama)** を起動し、軽量な視覚言語モデル `moondream` (約 1.7 GB) を取得します。

```bash
docker run -d --name iw3ip-ollama -p 11434:11434 -v iw3ip_ollama:/root/.ollama ollama/ollama
docker exec iw3ip-ollama ollama pull moondream
```

`Conflict. The container name "/iw3ip-ollama" is already in use` と表示された場合は、前に起動したコンテナ (たとえば [蓄積した VLM の説明文を自然言語で検索する](vlm-caption-search.md) で起動したもの) が残っています。`docker run` の代わりに `docker start iw3ip-ollama` で起動し、続けて `ollama pull` を実行します。

docker-compose.yml の `vlm` サービスはホストにポート 11434 を公開していないので、PC 上のプログラムから使えるように、別のコンテナとして起動します。Ollama のデスクトップアプリなどがすでに 11434 番を使っていると起動できないので、先に終了します ([トラブルシュート](../operations/troubleshooting.md) の 10)。

**ターミナル 2: 模擬のクラウド AI**。`--ollama-url` を付けると、受け取った依頼を手元の Ollama に回して、本物らしい説明を返します。

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
python3 mock_cloud_server.py --port 18080 --ollama-url http://localhost:11434 --ollama-model moondream
```

```
[cloud] mock cloud AI on http://127.0.0.1:18080 (forwarding to http://localhost:11434 (moondream))
[cloud] received data is saved under .../privacy_compare/received
```

## 2. 4 つの構成で AI に渡す

**ターミナル 3** で比較を実行します。ウェブカメラから 1 枚撮って、4 つの構成で順に AI に渡します。カメラが無い場合は `--image 画像.jpg` を付けます。

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate
python3 answer_program.py --out-dir results
```

合成の顔画像 1 枚 (StyleGAN2 で作った顔の JPEG) を `--image` で渡して実行した結果の一例です。Apple M3、メモリ 24 GB の Mac で、Ollama を Docker Desktop 上で CPU だけで動かし (Docker には CPU 8 個とメモリ約 8 GB を割り当て)、4 構成あわせて約 2 分でした。最初の A の時間には、moondream をメモリに読み込む時間が含まれます。続けてもう一度実行すると、4 構成とも 20 秒以内でした。時間は PC の性能や負荷によって大きく変わり、CPU だけの PC では、1 つの構成に数分以上かかることもあります。

| 構成 | PC の外に出たもの | 送った画像 (バイト) | 送った文字 (字) | 時間 (秒) | AI の説明 (冒頭) |
|---|---|---|---|---|---|
| A raw image -> cloud VLM | 画像と文字 | 49467 | 30 | 68.2 | The image shows a man with a beard and glasses, wearing a gray sweater. ... |
| B raw image -> local VLM | なし | 0 | 0 | 6.3 | The image shows a man with a beard and glasses, wearing a gray sweater. ... |
| C faces blurred (1) -> cloud VLM | ぼかした画像と文字 | 29791 | 30 | 31.5 | The image shows a close-up of a person's face, with the head and shoulders blurred out, ... |
| D meaning (text only) -> cloud LLM | 文字だけ | 0 | 325 | 14.8 | The image is a privacy-preserving summary of one camera frame. There is one person in the image, ... |

結果は `results/` に保存されます。

- `results/report.md` — 上の比較表 (上の表は日本語に直したものです。`report.md` では、見出しが英語 (`config`、`left the PC` など) で、「PC の外に出たもの」の列は `image + text`、`nothing`、`text only` になります)
- `results/outbound.jsonl` — 1 回の送信ごとに、送った内容と AI の答え
- `results/frame.jpg` / `results/frame_blurred.jpg` — 撮った画像と、顔をぼかした画像

この例では、模擬クラウドもローカルも同じ `moondream` で答えているので、A と B の説明は同じです。本物のクラウドの VLM はもっと大きなモデルで、より詳しく説明します。時間は PC の性能で大きく変わります。

## 3. クラウドが受け取ったものを確かめる

模擬クラウドのターミナルには、受け取るたびに 1 行表示されます。

```
[cloud] #001 A: image 49467 bytes, text 30 chars -> saved to received/
[cloud] #002 C: image 29791 bytes, text 30 chars -> saved to received/
[cloud] #003 D: image 0 bytes, text 325 chars -> saved to received/
```

前に実行したときのファイルが `received/` に残っていると、番号はその続きから付きます (たとえば `#004` から)。下のファイル名も、その番号に読み替えます。

受け取ったものは `received/` にそのまま保存されています。本物のクラウドのサービスなら、これが事業者のサーバに渡ります。

- `001_image1.jpg` (構成 A): 撮った画像そのもの
- `002_image1.jpg` (構成 C): 顔はぼかされていますが、髪型、服、背景はそのままです。画像の隅に小さな文字があれば、それも残ります
- `003.json` (構成 D): 画像は無く、文字だけです。`003.json` には受信の記録 (`id`、`received_at`、`tag`、`text` など) が入っていて、`text` には AI への指示文に続いて次の JSON が入っています

```json
{"people_count": 1, "objects": ["person"], "sensitive_region_types": ["face", "unknown_sensitive"], "privacy_risk_score": 0.9}
```

構成 D の答えには、「人は服を着ていない (the person is not wearing any clothing)」「文字は写っていない」など、受け取った JSON に書かれていないことが入っています。受け取ったのは人数、物体の種類、機微な領域の種類、`privacy_risk_score` だけで、服装や文字の有無は分かりません。文字だけを渡す方法は外に出るものが最も少ない一方で、判断に使える情報も少なくなり、AI が受け取っていないことを作り話で補うことがあります。

構成 C の答えも、送った画像はカラーなのに「白黒の画像 (in black and white)」と書いています。小さな VLM の説明は、そのまま信じずに、`results/` の画像と見比べて確かめます。

## 4. 演習: 課題用プログラムを完成させる

`problem_program.py` には `TODO` が 2 つあります。

- **TODO 1 `redact_faces()`**: 検出した顔の領域をぼかす。`cv2.GaussianBlur` を使い、髪の生え際やあごも隠れるように領域を少し広げる
- **TODO 2 `sir_to_text()`**: クラウドに送る意味データを作る。人数、物体の種類、機微な領域の種類、`privacy_risk_score` だけを残し、個人の識別子、領域の座標、フレームの ID は含めない

```bash
python3 problem_program.py --out-dir results_mine
```

`results_mine/frame_blurred.jpg` で顔が隠れていること、`received/` の最新の `.json` に座標や識別子が入っていないことを確かめます。解答用プログラムと結果を比べてください。

## 5. 比べて考える

次の表を埋めて、4 つの構成を比べます。

| 観点 | A | B | C | D |
|---|---|---|---|---|
| PC の外に出たもの | | | | |
| 外に出たものから、個人を特定できる手がかり (顔、服装、文字、場所) | | | | |
| AI の説明の正確さ | | | | |
| 時間 | | | | |
| クラウドの費用 (本物のサービスなら発生するか) | | | | |

考えてみよう:

1. 防犯や見守りの用途で、地域の人にデータを共有するなら、どの構成を選びますか。理由も書いてください。
2. 構成 C で顔をぼかしても残る手がかりを、どうすれば減らせますか (例: 服装の色を落とす、文字の領域も隠す、解像度を下げる)。
3. 構成 D で AI が誤った判断をしないよう、送る意味データに何を足せばよいですか。足すほど、何が外に出やすくなりますか。
4. IW3IP の Consent VC ([データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md)) の目的 (`purpose`) や段階アクセスの Tier ([信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md)) と組み合わせるなら、どの構成をどの相手に許しますか。

## 6. よくある問題

- **`Face detector model not found`**: 顔検出のモデル (`publisher/models/face_detection_yunet_2023mar.onnx`) が見つかりません。教材リポジトリの中のプログラムを動かしているかを確認し、教材リポジトリを最新にします (`git pull`)。
- **構成 D の意味データが `{"people_count": 0, "objects": [], "sensitive_region_types": [], "privacy_risk_score": 1.0}` になる**: publisher の解析が失敗しています。教材リポジトリのトップで `docker compose -f infra/docker-compose.yml logs publisher | grep "semantic analyze failed"` を実行し、失敗の理由を確認します。教材リポジトリを最新にして (`git pull`)、publisher を `--build` 付きで起動し直します。`SEMANTIC_ANALYZER_BACKEND=vision` を付け忘れた場合は、固定の模擬データが返ります。
- **構成 B が `skipped: local VLM not reachable` になる**: Ollama が起動しているか (`docker ps`)、ポート 11434 で待ち受けているかを確認します。
- **時間がかかりすぎる**: CPU だけの PC では、1 回の説明に数十秒から数分以上かかります。答えの長さは 120 トークンに制限しています。`answer_program.py` と `mock_cloud_server.py` は、どちらも 1 回の依頼を既定で 600 秒まで待ちます。延ばすときは、両方に同じ秒数の `--timeout` を指定します。A、C、D では、模擬クラウドが依頼を受けてから手元の Ollama に聞くので、`answer_program.py` だけを延ばしても、模擬クラウドが 600 秒で待つのをやめ、`HTTP 504` の答えになります。たとえば、模擬クラウドを止めて `python3 mock_cloud_server.py --port 18080 --ollama-url http://localhost:11434 --ollama-model moondream --timeout 1200` で起動し直し、`answer_program.py` にも `--timeout 1200` を付けます。待ち時間を超えた構成は、答えの代わりに `timed out after ... s` と記録され、残りの構成は続けて実行されます。流れだけを確かめたい場合は、模擬クラウドを `--ollama-url` なしで起動します (`python3 mock_cloud_server.py --port 18080`)。手元の Ollama に回さず、決まった文の答え (受け取った画像と文字の量だけを述べる文) をすぐに返すので、A、C、D はすぐ終わります。
- **カメラが開けない**: [USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) のトラブル項目を参照するか、`--image` で画像を渡します。

## 7. 後片付け

ターミナル 2 の模擬クラウドを Ctrl+C で止めてから、撮った画像と、模擬クラウドが受け取ったデータを削除します。`examples/hands_on/privacy_compare` に移って削除し、教材リポジトリのトップに戻ってからコンテナを止めます。

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
rm -rf results results_mine received
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile vlm down
```

Ollama のコンテナ (`iw3ip-ollama`) は、次のページでも使います。次のページに進む場合は、残しておきます。進まない場合だけ、`docker rm -f iw3ip-ollama` で消します。

このページで publisher に送るのは、構成 D の `/semantic/analyze` だけです。`/semantic/analyze` は画像を解析して意味データを返すだけで、画像を保存しないので、publisher のボリュームに消す画像はありません。前のページで送った画像がまだ残っている場合は、前のページの [後片付け](local-vlm-distribution.md#後片付け) のとおり消します。

このページで取得した moondream (約 1.7 GB) だけが不要なら、コンテナを消す前に `docker exec iw3ip-ollama ollama rm moondream` で削除します。`iw3ip_ollama` ボリュームには、ほかのページで取得したモデル (たとえば、次のページの `qwen3.5:4b`、約 3.3 GB) も入っていることがあります。`docker volume rm iw3ip_ollama` でボリュームごと削除すると、それらもすべて消えます。削除する前に、`docker exec iw3ip-ollama ollama list` で中身を確かめます。

## 次に進む

次は [蓄積した VLM の説明文を自然言語で検索する](vlm-caption-search.md) です。3.1 で付けた説明文を記録にまとめ、ローカルの LLM で検索します。

- 先に [7. 後片付け](#7-後片付け) のとおり、模擬のクラウド AI と publisher を止めます。次のページも Ollama のコンテナ (`iw3ip-ollama`、ポート 11434) を使うので、`docker rm -f iw3ip-ollama` を実行しなかった場合は、そのまま使えます。消した場合は、次のページの §1 で起動し直します。
- 次のページで使う LLM のモデル (`qwen3.5:4b`) も同じボリューム (`iw3ip_ollama`) に入るので、ボリュームは消さずに残しておくと、取得し直す手間が省けます。

## 関連ページ

- [ローカル VLM でカメラデータを意味づけ](local-vlm-distribution.md) — ローカルの VLM と意味データを基盤で流通させる
- [意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md) — 受け取る人の信頼度に応じて、顔のぼかしや説明文を出し分ける
- [USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) — カメラの取り込みの基礎
