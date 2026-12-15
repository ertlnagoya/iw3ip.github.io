# 意味レベルで段階化する (VLM と意味的中間表現 / Stage T)

[信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md)（§0〜§7）と [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md)（§8〜§11）の続きです。映像を意味的中間表現に変換し、受信者の信頼度に応じて出力を変えるレンダリング（trust-aware rendering）までを扱います。節番号は 1 ページ目からの通し番号（§12〜§13）です。

> **やること**: VLM による推論と顔のブラー処理で派生データを生成して tier 別に出し分け、意味的中間表現 (SIR) による信頼度別レンダリングを動かす
>
> **前提**: [信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md) の §0〜§7 と、[画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md) の §8〜§11 を済ませていること
>
> **起動しておくもの**: なし。§12.2 で publisher、mosquitto、VLM (Ollama) を起動します
>
> **使うもの**: PC + スマホ (iw3ip-wallet)、`--profile vlm` で起動する publisher（Ollama）
>
> **所要時間**: 約 60〜90 分（初回は VLM のモデル取得に時間がかかります）

!!! note "このページの位置付け"
    - Part 2 の 2.5 の 3 ページ目です ([ハンズオン](index.md#25-信頼度に応じた段階アクセス-stage-t--p))。
    - 前のページ: [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md)
    - 次のページ: [画像の来歴を証明する (C2PA / Stage P)](c2pa-provenance.md)
    - ローカルの VLM は、Part 3 の [ローカル VLM でカメラデータを意味づけ](local-vlm-distribution.md) でも扱います。順番はどちらが先でも構いません。このページは §12.2 で VLM を自分で起動するので、このページだけで進められます。

## 12. 意味レベルの段階化（VLM + 顔ブラー）

§1〜§11（1 ページ目の [信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md) と 2 ページ目の [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md)）のアクセス制御は、メディアのキーを応答から省く方式でした（Tier 2 では
動画のキー、Tier 1 では画像のキーも含まれません）。§12 では、同じ素材に
VLM（Vision Language Model。画像を入力に取れる言語モデル）による推論と、
顔のブラー処理を適用して派生データを生成し、tier 別に
出し分ける仕組みを動かします。これにより Tier 1 の受信者にも、
プライバシー情報を除いた要約テキストを渡せます。

設計の根拠は [段階アクセスの設計仕様](data-user-vc-tiered-spec.md#tier-vlm) の「tier 拡張: 意味レベルでの段階化」
を参照してください。

### 12.1 新しい tier 定義

| Tier | アクセスレベル | 例 (score) | 出力する派生データ |
|---|---|---|---|
| **3** Full | `full` | 政府機関 + crime + ISO27001 (80) | 生 image / video + 顔ブラー画像 + 詳細文 + 概要文 |
| **2** Access | `access` | 企業 + research + ISO27001 (75) | **顔ブラー済 image** + **詳細文**（人名・物体名あり）+ 概要文 |
| **1** Summary | `summary`（新） | 企業 + 不明な purpose + legalCompliance のみ (50〜59) | **概要文のみ**（PII redact 済、image 無し） |
| 0 Denied | `denied` | 不適格 (<50) | イベントのみ (画像・動画・説明文なし) |

`access` と `denied` の間に、新しい `summary` tier が加わります。publisher の環境変数 `VLM_BACKEND` が空でないとき（§12.2 で設定します）だけ、
score 50〜59 が `summary` になります。`VLM_BACKEND` が空なら、`--profile vlm` で Ollama を起動していても、従来どおり 60 未満は `denied` です。
`/platform/data` のレスポンスに次のキーが増えます:

| キー | 内容 | 露出する tier |
|---|---|---|
| `image_url_redacted` | 顔をブラーした image の URL | 2 + 3 |
| `image_cid_redacted` | 同 IPFS CID（案 C 有効時） | 2 + 3 |
| `description_full` | VLM が生成した詳細記述（人名・固有名詞あり） | 2 + 3 |
| `description_summary` | VLM が生成した概要（PII redact 済） | 1 + 2 + 3 |
| `description_model` | 推論に使った VLM のモデル ID + バージョン（監査用） | 全 tier |
| `description_generated_at` | 推論時刻（ISO8601） | 全 tier |
| `processing_warnings` | 推論やブラーが失敗したステップを列挙（§12.7 の degrade 通知） | 全 tier |

### 12.2 `--profile vlm` で起動

VLM と顔ブラーは **opt-in**（明示的に有効にしたときだけ動く機能）です。4 段階の tier に切り替わるのは、publisher の環境変数 `VLM_BACKEND` が空でないときです。`--profile vlm` は Ollama のコンテナを起動するだけで、`VLM_BACKEND` が空なら §1〜§11 と同じ 3 段階の tier 投影で動きます。

publisher の環境変数を VLM 用に設定してから起動します（compose ファイルが受け取る環境変数を
シェルで `export` するか、`.env` に書きます）。macOS の Docker ではモデルが CPU で動きます。CPU だけで動かすときの推論時間は、PC の負荷で大きく変わります。ほかの処理が少ない Mac（Apple M3。Docker に CPU 8 個とメモリ 7.7 GB を割り当て）では、llava の推論は 1 回 15〜70 秒で、既定の待ち時間 180 秒に収まりました。ほかの処理で PC が混んでいたとき（load average 80 以上）は、1 回に 3〜8 分かかりました。このような場合に備えて、`VLM_TIMEOUT_SEC=600` で延ばします。GPU のない PC では、既定の llava の代わりに軽い moondream を使います（`VLM_MODEL=moondream`）。moondream は、同じ Mac で 1 回 1〜15 秒でした。PC が混んでいると、llava は 600 秒でも推論が終わらず、タイムアウトすることがあります。`--profile vlm` を付けると、Ollama service と、`VLM_MODEL` のモデル（既定は llava）を事前に pull する `vlm-pull` が一緒に起動します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
export VLM_BACKEND=ollama
export IMAGE_REDACTION_BACKEND=opencv
export VLM_MODEL=moondream   # GPU のない PC の場合。llava を使う場合は、この行を省きます
export VLM_TIMEOUT_SEC=600
docker compose -f infra/docker-compose.yml --profile vlm up -d \
  publisher mosquitto vlm vlm-pull
```

環境変数を変えて起動すると、publisher のコンテナは作り直されます。メモリに保存していた claim、ViewerToken、イベントの行は消えるので、あとの §12.4 で claim と提示をやり直します。

`vlm-pull` がモデルを pull し終わるまで待ちます（初回のみ。llava は約 4.7 GB、moondream は約 1.7 GB あります）。

```bash
docker compose -f infra/docker-compose.yml logs -f vlm-pull
```

`vlm model moondream ready`（llava の場合は `vlm model llava ready`）の行が出ると、pull が終わった `vlm-pull` が止まり、`logs -f` も自動で終わります。終わらない場合は、その行を確かめてから Ctrl+C で抜けます。

publisher が起動していることを確認します。

```bash
curl -s http://localhost:8080/health | jq .
```

期待する出力:

```json
{
  "status": "ok",
  "service": "publisher"
}
```

#### 12.2.1 画像つきのイベントを流す

`description_*` や `image_url_redacted` は、`VLM_BACKEND` を設定したあとに流したイベントの行にだけ付きます。同意を登録し、画像つきのイベントを流します。新しいターミナルでは、先に `cd ~/program/Blockchain_IoT_Marketplace` で教材リポジトリに移動し、`export HOST_IP='<PC の LAN IP>'` を実行します ([ハンズオン](index.md#host-ip) を参照)。`--image` を省くと、教材リポジトリにある 16×16 ピクセルの灰色の画像を使います。この画像でも顔ブラーの処理は動き、`image_url_redacted` は作られますが、顔が写っていないので、ぼかされる箇所はありません。顔がぼかされる様子を確かめたい場合は、任意で `--image '<顔が写った画像のパス>'`（合成画像など）を付けて実行します。以前にこのスクリプトを実行していて、古い fixture（画像データを含まない 155 バイトの JPEG）が残っている場合は、先に `git pull` します。スクリプトが fixture を新しい画像に自動で置き換えます。

このページで publisher に送る画像と動画 (§13 で `/provider` ページから送るものも含む) は、publisher のデータ用のボリューム (`infra_publisher_data`) に残ります。あとの [後片付け](#後片付け) で消せるように、送る前に、教材リポジトリのトップで印を付けます。

```bash
python3 examples/hands_on/media_cleanup.py --mark
```

```
[cleanup] mark set in iw3ip-publisher: media stored from now on can be deleted with --since-mark
```

`media names stored after the previous mark are not deleted yet` と表示されて止まった場合は、前に印を付けたあとに publisher に保存されたファイルが、まだ消されずに残っています。`python3 examples/hands_on/media_cleanup.py --since-mark` で消してから、もう一度 `--mark` を実行します。

```bash
curl -s -X POST localhost:8080/consents \
  -H 'content-type: application/json' \
  -d @examples/consent_possible_littering.json | jq .status
python3 examples/hands_on/data_user_vc_tiered/provider_with_media.py \
  --base-url http://$HOST_IP:8080
```

!!! note "タイムアウトしても行は届いている"
    `/simulate/publish` は、VLM の推論が終わってから応答します。CPU だけの PC では推論に数十秒から数分かかるため、スクリプト側の待ち時間を超えて `TimeoutError` などで終わることがあります (待ち時間は既定 600 秒で、環境変数 `HANDS_ON_HTTP_TIMEOUT` で変えられます。古い教材リポジトリでは 10 秒なので `git pull` します)。publisher 側の処理は続いているので、行は推論が終わったあとに記録されます。次のコマンドで、`raw_topic` が `homeassistant/event/possible_littering` で `action` が `allow` の行が増えたことを確認します。

    ```bash
    curl -s localhost:8080/audit/logs \
      | jq '[.[] | select(.raw_topic == "homeassistant/event/possible_littering")][0] | {ts, action, reason}'
    ```

    PC が混んでいると、CPU 上の LLaVA は 1 回の推論に数分かかり、`VLM_TIMEOUT_SEC`（既定 180 秒）を超えると `processing_warnings: ["vlm_unavailable"]` になります。CPU だけの PC では `export VLM_TIMEOUT_SEC=600` を設定して起動し直すか、軽量な `moondream` を使います（`export VLM_MODEL=moondream`。モデルの pull のしかたは §13.3 を参照。§12.10 に比較があります）。

### 12.3 4 種類の DataUserVC オファー

[§2](data-user-vc-tiered.md#2-3-種類の-datauservc-オファーを作る) の 3 種類に、summary tier 用のオファーを追加します。

それぞれの URL を PC のブラウザで開き、表示された QR コードをウォレットで読み取ります。

#### 12.3.a Tier 3（full）— §2a と同じ

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=GovernmentOrganization&purpose=CrimeSearch&legal_compliance=true&data_handling_policy=ISO27001&misuse_record=false
```

#### 12.3.b Tier 2（access）— §2b と同じ

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=Enterprise&purpose=Research&legal_compliance=true&data_handling_policy=ISO27001&misuse_record=false
```

#### 12.3.c Tier 1（summary, 新）— 企業 + 不明な purpose + legal compliance のみ

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=Enterprise&purpose=unknown&legal_compliance=true&data_handling_policy=other&misuse_record=false
```

score = 20 + 5 + 15 + 0 + 10 = 50 -> summary (`VLM_BACKEND` を設定したときのみ)

#### 12.3.d Tier 0（denied）— §2c と同じ

VLM 拡張を有効にすると tier は 4 段階になり、summary が Tier 1、denied が Tier 0 になります。[§2c](data-user-vc-tiered.md#2c-tier-1deniedプロファイル--企業--研究--ポリシーなし--濫用記録あり) の「Tier 1（denied）」は、VLM 拡張を使わない 3 段階の場合の呼び方で、同じプロファイルを指します。`denied` は trustScore による判定の名前です。現在の実装では、判定が `denied` でも購入の申告 (`/marketplace/claim`) は拒否されません。イベントだけを閲覧できる PurchaseViewerVC (`PurchaseViewerVC.event`) が発行され、画像・動画・説明文は応答に含まれません。

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=Enterprise&purpose=Research&legal_compliance=false&data_handling_policy=Other&misuse_record=true
```

### 12.4 4 通りの `/marketplace/claim` と `/platform/data` 比較

[§3〜§4](data-user-vc-tiered.md#3-marketplaceclaim-を-3-通り呼び出す) と同じ要領で、4 通りそれぞれについて claim、PurchaseViewerVC の提示、ViewerToken の取得、
`/platform/data` の取得を行います。対象の行は §12.2.1 で流したものです。

claim の `data_user_attrs` には、12.3.a〜d のオファー URL と同じ属性を入れます。`tx_hash` は claim ごとに変えます。trustScore は `trust_score.py` の計算で、tier は `VLM_BACKEND` を設定しているときの判定です。

| プロファイル | `tx_hash` | `data_user_attrs` | trustScore → tier |
|---|---|---|---|
| 12.3.a Tier 3 | `0xdemo-vlm-tier3` | `{"entityType":"GovernmentOrganization","purpose":"CrimeSearch","legalCompliance":true,"dataHandlingPolicy":"ISO27001","misuseRecord":false}` | 80 → `full` |
| 12.3.b Tier 2 | `0xdemo-vlm-tier2` | `{"entityType":"Enterprise","purpose":"Research","legalCompliance":true,"dataHandlingPolicy":"ISO27001","misuseRecord":false}` | 75 → `access` |
| 12.3.c Tier 1 | `0xdemo-vlm-tier1` | `{"entityType":"Enterprise","purpose":"unknown","legalCompliance":true,"dataHandlingPolicy":"other","misuseRecord":false}` | 50 → `summary` |
| 12.3.d Tier 0 | `0xdemo-vlm-tier0` | `{"entityType":"Enterprise","purpose":"Research","legalCompliance":false,"dataHandlingPolicy":"Other","misuseRecord":true}` | 25 → `denied` |

たとえば 12.3.c の claim は次のとおりです。ほかの 3 つは、`tx_hash` と `data_user_attrs` を上の表の値に変えて実行します。

```bash
curl -s -X POST localhost:8080/marketplace/claim \
  -H 'content-type: application/json' \
  -d '{
    "merchandise_address": "0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9",
    "buyer_eth_addr": "0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC",
    "tx_hash": "0xdemo-vlm-tier1",
    "dataset_id": "home/event/possible_littering",
    "data_user_attrs": {"entityType":"Enterprise","purpose":"unknown","legalCompliance":true,"dataHandlingPolicy":"other","misuseRecord":false}
  }' | tee /tmp/claim.json | jq '{claim_id, offer_url}'
```

1 ページ目の §4 で受け取ったカードがウォレットに残っていると、ここで受け取るカードと同じ名前で並びます。古いカードを提示すると、VLM の説明文や加工した画像は出ません。先に古いカードをウォレットから削除するか、提示後に `docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep viewer_token_issued | tail -n 1` を実行し、出力された JSON の `"message"` にある `views=` を確かめます。Tier 3 は `event+image+video+image_redacted+description_full+description_summary`、Tier 2 は `event+image_redacted+description_full+description_summary`、Tier 1 は `event+description_summary`、Tier 0 は `event` になります。

`VLM_BACKEND` を設定しているとき、レスポンスに含まれるキーは次のように変わります。

| プロファイル | `event` | `image_url` | `video_url` | `image_url_redacted` | `description_full` | `description_summary` |
|---|---|---|---|---|---|---|
| 12.3.a Tier 3 (full) | あり | あり | あり | あり | あり | あり |
| 12.3.b Tier 2 (access) | あり | **なし** | **なし** | あり | あり | あり |
| 12.3.c Tier 1 (summary) | あり | **なし** | **なし** | **なし** | **なし** | あり |
| 12.3.d Tier 0 (denied) | あり (イベントのみ) | **なし** | **なし** | **なし** | **なし** | **なし** |

§12.2.1 を既定の灰色の画像で実行した場合も、キーの有無はこの表のとおりです。ただし、`image_url_redacted` の画像には顔が無いのでぼかされた箇所はなく、`description_*` は無地の灰色の画像についての短い文になります。

`VLM_BACKEND` が空なら従来どおり（[§4](data-user-vc-tiered.md#4-purchaseviewervc-を発行--提示--platformdata) と同じ）3 段階の tier 投影になり、新しいキーは応答に含まれません。
この状態で 12.3.c の claim を送ると `denied` になります（summary tier は `VLM_BACKEND` を設定したときだけ
使われます）。

summary tier の claim でも、ウォレットに届くカードは「イベントのみ」(`PurchaseViewerVC.event`) の名前で表示されます。発行される VC の `allowed_views` には `description_summary` が入っているので、`/platform/data` で見える内容は summary tier のとおりです。

### 12.5 顔ブラーの確認方法

Tier 2 で受信した `image_url_redacted` の URL をブラウザで開くと、
元画像（`image_url`）と同じ構図で、人物の顔がぼかされた画像が返ります。

§12.2.1 を既定の灰色の画像で実行した場合は、顔が検出されないので、`image_url_redacted` には元画像と同じ見た目の灰色の画像が表示されます。下の例のように顔がぼかされるのを見るには、§12.2.1 で `--image` に顔が写った画像を指定してイベントを流し直し、§12.4 と同じ手順で Tier 2 の `/platform/data` を取得します。

| 元 (`image_url`, Tier 3 のみ) | ブラー後 (`image_url_redacted`, Tier 2+) |
|---|---|
| ![pre-redaction](images/data-user-vc-tiered/vlm/V4-original.jpg){ width="300" } | ![post-redaction](images/data-user-vc-tiered/vlm/V4-redacted.jpg){ width="300" } |

(2026-04-30 時点の Haar cascade・51×51 固定で作った例です。現在の既定の YuNet では、顔の幅に合わせて強くぼかします。)

publisher は内部で次の順に処理します。

1. 元画像を `/media/<sha>.<ext>` から fetch
2. OpenCV の YuNet（`cv2.FaceDetectorYN`、CNN による顔検出器）で顔検出
3. 検出された顔領域に Gaussian blur を適用（カーネルの大きさは顔の幅に合わせて大きくなり、最小 51×51 です。顔が大きいほど強くぼかします）
4. 同じ extension で再エンコード → publisher 自身の `/media/upload` に POST
5. 戻ってきた URL/CID を `image_url_redacted` / `image_cid_redacted` に設定

ぼかしの処理は、イベントを publish するたびに行われます (`/platform/data` で読むときには行いません)。同じ画像から作ったブラー済み画像は、`/media/upload` の sha256 による重複排除で、
同じものが重ねて保存されることはありません。

!!! note "MVP（最小構成の実装）の制限"
    顔検出器 (YuNet) が見つけられなかった顔 (小さすぎる顔、大きく隠れた顔など) には、ブラーがかかりません。
    顔検出器は publisher の設定 `face_detector` で選び、既定は `yunet` です (`haar` にすると、以前の正面顔だけを検出する Haar cascade になります)。ナンバープレート / IDバッジ / 画面 (鋭い矩形) などの検出器の追加は、
    [仕様の将来課題](data-user-vc-tiered-spec.md#tier-vlm) に記録しています。

### 12.6 VLM 出力の確認

Tier 2 / 3 で取得した `description_full` と Tier 1 の `description_summary` を
並べると、人名・固有名詞が除かれているかを確認できます。

先に、§12.4 と同じ手順で Tier 3 (12.3.a) の PurchaseViewerVC を提示し、publisher のログの `viewer_token_issued` 行 (`docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep viewer_token_issued | tail -n 1`) の `"message"` にある `token=` の値を `export VIEWER_TOKEN_TIER3='<token= の値>'` で入れます。ViewerToken の有効期限は 60 秒なので、入れたらすぐに次を実行し、Tier 3 で全キーを取得します。`/platform/data` の `rows` は古い順に並ぶので、`.rows[-1]` で最後の行 (いちばん新しく流したイベント) を見ます。

```bash
curl -s -H "authorization: Bearer $VIEWER_TOKEN_TIER3" \
     'localhost:8080/platform/data?dataset_id=home/event/possible_littering' \
  | jq '.rows[-1] | {description_full, description_summary, description_model}'
```

出力の例 (説明用に作った例です。実際の出力ではありません):

```json
{
  "description_full": "John Smith dropped a Coca-Cola bottle near the Hibiya station entrance at around 14:32.",
  "description_summary": "An adult dropped a piece of litter near a public location during the afternoon.",
  "description_model": "ollama/llava"
}
```

これは人物が写った画像の場合の例です。既定の灰色の画像では、どちらも無地の画像であることを述べる短い文になります。

`description_full` には人名（"John Smith"）・ブランド（"Coca-Cola"）・場所（"Hibiya
station"）が残り、`description_summary` には「an adult / public location /
afternoon」のような一般化された語が出ます。
moondream の概要文は llava より redact が弱く、ブランド名などが残ることがあります (`publisher/app/vlm_client.py` のコメント参照)。

!!! warning "redact 失敗の可能性"
    LLaVA などの汎用 VLM は確率的に動作するので、`description_summary` から
    PII を完全には除けない場合があります。
    たとえば、プロンプトの指示に反して人物の服の色や髪型を残す、特定の建物名を
    一般名詞と認識して残す、といった例です。
    仕様では、漏れの検出を後段のチェック処理（post-check）に分け、研究課題として
    記録しています（[仕様の「redact 失敗の検出」](data-user-vc-tiered-spec.md#redact-失敗の検出研究課題)）。
    実運用では、Tier 1 の出力を人手でレビューする工程を挟むのが安全です。

### 12.7 degrade ケース（VLM / blur が停止したとき）

VLM か顔ブラーのどちらかが失敗しても publish は止まりません。機能を縮退（degrade）させて
処理を続け、`processing_warnings[]` で受信側に状況を通知します。

VLM だけを停止する場合は、次のコマンドで vlm を止めます。

```bash
docker compose -f infra/docker-compose.yml stop vlm
```

この状態で §12.2.1 の `provider_with_media.py` でイベントを流します。ViewerToken の有効期限は 60 秒なので、前に入れた ViewerToken はもう使えません。§12.4 と同じ手順で新しい ViewerToken を取り直してから `/platform/data` を取得します。応答の最後の行は次のようになります。

- `processing_warnings` に `vlm_unavailable` が出ます
- 顔ブラーは VLM を使わないので、`image_url_redacted` は生成されます（既定の灰色の画像では、顔が無いので何もぼかされません）
- `description_*` のキーは含まれません

両方を停止する場合は、同じく vlm を止めたうえで、publisher の `IMAGE_REDACTION_BACKEND` を空にして起動し直します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml stop vlm
VLM_BACKEND=ollama VLM_MODEL=llava VLM_TIMEOUT_SEC=600 IMAGE_REDACTION_BACKEND= \
  docker compose -f infra/docker-compose.yml --profile vlm up -d publisher
```

§12.2 で `export` した環境変数が残っていない新しいターミナルでも、4 段階の tier のまま起動し直せるように、`VLM_BACKEND` などをコマンドの先頭で指定しています。§12.2 で `VLM_MODEL=moondream` を使った場合は、`VLM_MODEL=llava` を `VLM_MODEL=moondream` に変えます。

publisher を起動し直すと、メモリに保存していた claim と行は消えます。§12.2.1 でイベントを流し直し、§12.4 で claim と提示をやり直して新しい ViewerToken を取得します。その ViewerToken で `/platform/data` を取得すると、応答の最後の行は次のようになります。

- `processing_warnings` に `vlm_unavailable` が出ます
- Tier 2 と Tier 1 の受信者は、画像のキーも `description_*` のキーも受け取らず、event だけになります

`IMAGE_REDACTION_BACKEND` を空にすると、顔ブラー処理そのものが無効になります。
処理を試みて失敗したわけではないので、`redaction_unavailable` は出ません
（`redaction_unavailable` は、opencv などの backend を指定したうえでブラーに失敗したときにだけ出ます）。
また `VLM_BACKEND` は設定されたままなので、tier の対応は §12.1 の 4 段階のままです。
`VLM_BACKEND` が空のときの 3 段階の投影には戻りません。

degrade 時も、Tier 3 では `image_url` / `video_url` がそのまま残ります。
受信側は、期待したキーが無いときに `processing_warnings` を確認すれば状況が分かります。

### 12.8 既存 §11 (PWA Provider) との関係

[§11](data-user-vc-tiered-media.md#11-pwa-providerデータ提供者向け-pwa) の `/provider` ページからアップロードして Publish した画像は、`VLM_BACKEND` を
設定していればそのまま VLM パイプラインを通ります。provider 側のページに変更はなく、
派生データはサーバー側で自動的に生成されます。受信側の `/viewer` は、
Tier 2 で生のキーが無い場合に `image_url_redacted` を 🔒 バッジ付きで表示し、
`description_full` と `description_summary` を緑とオレンジで並べて表示します。
`processing_warnings[]` がある行には警告バナーを表示します
（[Blockchain_IoT_Marketplace#48](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/48)
で実装済み）。

### 12.9 トラブルシュート

| 症状 | 対処 |
|---|---|
| `vlm-pull` が `Error: pull model manifest: file does not exist` | 指定したモデル名またはタグが Ollama のレジストリに存在しません。`VLM_MODEL` の綴りを確認してください（例: `llava`、`llava:7b`、`moondream`）。ネットワークに到達できない場合は、このメッセージではなく `dial tcp ... lookup registry.ollama.ai` や connection refused が出ます。疎通はホストから `curl -I https://registry.ollama.ai` で確認できます（何らかの HTTP 応答が返れば到達できています） |
| 1 回目の `/provider/publish` がタイムアウト | LLaVA の初回起動（cold start。モデルを VRAM にロードする処理）に 30〜60 秒かかります。GPU がある場合の目安です。CPU だけの場合は、PC の負荷で変わります（ほかの処理が少ない Mac で約 14 秒、PC が混んでいたときは約 1 分半でした）。`vlm-pull` のログに model ready が出ているか確認してください。出ていれば 2 回目以降は速くなります |
| `description_full` / `description_summary` が同じ内容 | LLaVA が prompt を区別していない可能性があります。`docker compose -f infra/docker-compose.yml logs vlm` で `/api/generate` の呼び出しが 2 回別々に来ているかを確認してください。同じ画像でも prompt が違うので、戻り値は別々になるはずです |
| `image_url_redacted` の画像で顔がぼけていない | 顔検出器 (既定は YuNet) が顔を見つけられていません。小さすぎる顔や大きく隠れた顔は検出されないことがあります。publisher のログの `opencv_blur_faces detector=yunet detected=<数>` で、検出した顔の数を確認します |
| `VLM_BACKEND` が空でも `description_*` キーが出る | 不具合です。VLM 拡張が無効なのに従来の tier 投影になっていない可能性があります。`tests/test_data_user_vc_tiered_vlm.py::test_pipeline_no_injectors_keeps_legacy_envelope` が pass することを確認し、再現する場合は issue を立ててください |
| `processing_warnings: ["vlm_unavailable"]` が常時出る | Ollama が応答していないか、`VLM_API_URL` が間違っています。publisher のイメージには curl が入っていないので、`docker compose -f infra/docker-compose.yml exec publisher python -c "import httpx;print(httpx.get('http://vlm:11434/api/version').text)"` で疎通を確認してください |

### 12.10 実機検証ログ

[§11.8](data-user-vc-tiered-media.md#118-実機検証ログ) と同じ形式で、VLM + 顔ブラーの実機検証ログを残します。

| シナリオ | 環境 | 状態 | 観測結果 |
|---|---|---|---|
| **V1** Tier 3 で生 + 派生キー揃う | macOS Chrome + Ollama (llava) | 部分検証 (2026-04-30) | pipeline ログで `vlm_describe_done full_len=280 summary_len=172` + `opencv_blur_faces detected=1` を確認。**`/platform/data` 経由の Tier 別投影は、OID4VP のフローが必要なため未実施** |
| **V2** Tier 2 で生キー欠落 / 派生キーあり | macOS Chrome | 未検証 | OID4VP のフローが必要なため未実施 |
| **V3** Tier 1 (summary) で text のみ | macOS Chrome | 未検証 | OID4VP のフローが必要なため未実施 |
| **V4** 顔ブラー視覚確認 | StyleGAN2 顔画像（人物識別不可な合成画像）→ publish → Tier 2 で受信 | **検証済 (2026-04-30)** | OpenCV が顔 1 つを検出し、Gaussian blur (51×51) を適用して、別ファイルとして再アップロード。顔を認識できない程度までぼけている。<br>[元画像](images/data-user-vc-tiered/vlm/V4-original.jpg) → [ブラー後](images/data-user-vc-tiered/vlm/V4-redacted.jpg) |
| **V5** description_full vs summary の品質 | StyleGAN2 sample | 部分検証 | VLM の 2 段階のプロンプトがどちらも完了（`full_len=280`, `summary_len=172`）。**実際のテキストの比較は、ViewerToken 経由の取得が必要なため未実施** |
| **V6** VLM を停止した状態の degrade | timeout 60s で実質 vlm_unavailable | 検証済 (2026-04-30) | `vlm describe failed: ollama call failed: timed out` → pipeline が `processing_warnings: ["vlm_unavailable"]` を出力し、image_url_redacted は問題なく生成。その後タイムアウトを延長した（下の表の 2）が、degrade の基本動作は確認できている |
| **V7** redact 失敗事例の収集 | 大規模 sample | 研究課題 | 仕様の post-check の実装が前提。今回の実機検証では未着手 |

#### 実機検証で見つかった追加バグ / 制約

V1〜V6 の実施中に、運用上の問題が 3 件見つかりました。この節の時間は、2026 年 4 月に macOS の Docker Desktop で Ollama を CPU だけで動かして測った値です (PC の機種とメモリは記録が残っていません)。2026 年 12 月に、ほかの処理が少ない Mac (Apple M3) で測り直したときは、llava の推論は 1 回 15〜70 秒でした (§12.2)。

| # | 症状 | 原因 / 対応 |
|---|---|---|
| 1 | `/provider/publish` 後に `vlm describe failed: ollama call failed: timed out` | CPU 上の LLaVA-7B 推論は **1 stage あたり約 186 秒**かかります（小さな画像でも同じです）。describe() は 2 stage なので、合計で約 6 分必要です |
| 2 | 当初の既定値 VLM_TIMEOUT_SEC=60 では完了しない | [Blockchain_IoT_Marketplace#45](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/45) で既定値を 180 秒に変更しました。CPU 環境ではさらに `VLM_TIMEOUT_SEC=600` の指定が必要です |
| 3 | ハンズオンで使うには、CPU 上の LLaVA-7B は処理時間が長すぎる | 軽量モデル（`bakllava`, `moondream`）か、GPU 環境 / 外部 API の利用を推奨します |

#### moondream で再検証した結果 (2026-04-30 追補)

ollama に `moondream`（1.7 GB。llava の約 1/3 のサイズ）を入れて、同じパイプラインを実行した結果です。

| 指標 | llava | moondream |
|---|---|---|
| モデルサイズ | 4.7 GB | **1.7 GB** |
| describe() の完了までの時間（CPU） | ~6 分 | **~21 秒〜5 分**（プロンプトと cold/warm 状態に依存） |
| 現在の実装の長い 2 段階プロンプト | 期待通りの長文 (`full_len=280, summary_len=172`) | **断片のみ** (`full_len=3, summary_len=10`) |
| 短いプロンプト ("Describe this image.") | 動作するが冗長 | **高品質**: "A man with a beard and glasses... blurred green landscape" |

**結論**: 軽量 VLM (moondream) は大幅に速い一方で、現在の長い 2 段階プロンプトにはうまく応答しません。
プロンプトをモデルごとに調整する（モデルごとに適した長さ・言い回しを別の dict で持つ）か、
全モデル共通の短いプロンプトに統一する必要があります。

短いプロンプトに統一すると、redact の強さを細かく指定できなくなります。そのため、モデルごとに調整した
プロンプトの表を `vlm_client.py` に持つ方針としました。現在の実装では `publisher/app/vlm_client.py` の
`_PROMPT_TABLE` が、moondream 用 (専用のプロンプトと応答テンプレート)、bakllava 用 (短いプロンプト)、llava 用 (長いプロンプト) を、
モデル名の先頭一致で選びます。表に無いモデルは長いプロンプトを使います。

#### V4 視覚比較

| 元画像（合成） | OpenCV Haar cascade ブラー後 |
|---|---|
| ![original](images/data-user-vc-tiered/vlm/V4-original.jpg){ width="300" } | ![redacted](images/data-user-vc-tiered/vlm/V4-redacted.jpg){ width="300" } |
| 顔の細部（目・鼻・口）を判別できる | 顔の中央の矩形領域が Gaussian blur で判別できない。背景・髪・耳・あごは元のまま |

合成画像（StyleGAN2 出力）を使ったので、実在の人物の PII は含まれていません。

実装と、backend を差し替えるための接続点（plug-in seam）は、ブランチ `feat/stage-t-vlm-tier-real-backends`
([Blockchain_IoT_Marketplace#44](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/44))
で追加し、ユニットテストで確認済みです (PR #44 の時点で、リポジトリ全体の 155 件が pass)。タイムアウトの延長は
[#45](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/45) で対応済みです。

## 13. 意味的中間表現と信頼度別レンダリング (semantic-tier 拡張)

§12 の VLM 段階化は、同じ素材から派生テキストと顔ブラー画像を生成して
信頼度別に出し分けるモデルでした。§13 ではこれを拡張し、

  **「映像 → 意味的中間表現 (SIR: Semantic Intermediate Representation) → 信頼度ポリシー → 信頼度に応じたレンダラ → 出力」**

という 4 層の処理を使います。プライバシーリスクのある領域 (顔・テキスト・画面・
白板・書類・名札・IDカード・ナンバープレート + unknown_sensitive) を bbox（bounding box。矩形領域）単位で
構造化し、信頼度ごとに何を見せるかを、ポリシーとレンダラの中で宣言的に決定します。失敗したときや
判定できないときは、開示しない動作になります。`/viewer` から呼ぶ `/semantic/render_url` は、
信頼度を ViewerToken の `allowed_views` からサーバ側で決めます（§13.8）。

詳細な設計根拠は
[段階アクセスの設計仕様](data-user-vc-tiered-spec.md) を参照してください
（§13 に対応する章は仕様ページにまだ無く、追加を予定しています）。

### 13.1 アーキテクチャ概観

```mermaid
flowchart TB
  U["iPhone Safari の /provider<br>§11.3 と同じフローでフレームをアップロード"]
  subgraph SA["publisher SemanticAnalyzer: /semantic/analyze"]
    SA1["MockSemanticAnalyzer<br>(テスト・MVP)"]
    SA2["VisionSemanticAnalyzer<br>(OpenCV YuNet + MSER)"]
    SA3["Apple Vision / Core ML / VLM<br>(将来課題)"]
  end
  SIR["Semantic Intermediate Representation (SIR) JSON"]
  TPE["TrustPolicyEngine<br>/semantic/render or /semantic/render_url"]
  TAR["TrustAwareRenderer"]
  OUT["Viewer Output"]
  U -->|"POST /media/upload"| SA
  SA --> SIR
  SIR -->|"正規化座標の bbox + sensitive_regions[] + events[] +<br>privacy_risk_score + analyzer_version"| TPE
  TPE -->|"ViewerTrustLevel ∈ {anonymous,low,medium,high,owner,admin}<br>→ DisclosurePolicy (allowed_outputs + mask_regions + audit_required)"| TAR
  TAR -->|"textSummary / eventList / redactedImage / lowResolutionImage /<br>maskedVideoFrame / originalFrame"| OUT
```

各層は独立してテストできます。解析の失敗、不明な信頼度、内部の例外のときは、
隠す動作になります（§13.6）。アナライザが見落とした領域はマスクされません。

### 13.2 信頼度マッピング

`ViewerTrustLevel` (6 段階) と `OutputKind` (6 種) の対応表:

| Level | textSummary | eventList | redactedImage | lowResolutionImage | maskedVideoFrame | originalFrame |
|---|---|---|---|---|---|---|
| `anonymous` | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| `low` | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| `medium` | ✓ | ✓ | **✓** | **✓** | ✗ | ✗ |
| `high` | ✓ | ✓ | ✓ | ✓ | **✓** | ✗ |
| `owner` | ✓ | ✓ | ✓ | ✓ | ✓ | **✓** (audit) |
| `admin` | ✓ | ✓ | ✓ | ✓ | ✓ | **✓** (audit) |

`privacy_risk_score` が 0.9 以上のときは、OWNER / ADMIN 以外で画像の出力がすべて外れます（§13.6）。
顔 (0.4) と unknown_sensitive (0.5) が 1 つずつ見つかると 0.9 になるので、人の写った写真では high でも文字だけになります。

`unknown_sensitive` は HIGH 以下で常にマスクします（HIGH だけは
`SEMANTIC_ALLOW_UNKNOWN_AT_HIGH=true` を明示的に設定すると解除できます）。

### 13.3 起動

§12.2 で `VLM_MODEL=moondream` を設定しなかった場合、`vlm-pull` が取得したのは既定値の `llava` だけです。ここでは `moondream` を使うので、
先に取得しておきます (取得済みなら、すぐに終わります)。§12.7 で vlm を止めた場合は、先に起動し直します。そのうえで、VLM tier (§12) を有効にした publisher に
`SEMANTIC_ANALYZER_BACKEND` 環境変数を加えて起動し直します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile vlm up -d vlm
docker compose -f infra/docker-compose.yml --profile vlm exec vlm ollama pull moondream
SEMANTIC_ANALYZER_BACKEND=vision \
  VLM_BACKEND=ollama VLM_MODEL=moondream VLM_TIMEOUT_SEC=600 IMAGE_REDACTION_BACKEND=opencv \
  docker compose -f infra/docker-compose.yml --profile vlm up -d publisher
```

環境変数を変えて起動すると、publisher のコンテナは作り直されます。メモリに保存していた claim、ViewerToken、イベントの行は消えるので、§13.5 に進む前に §12.2.1 でイベントを流し直し、§12.4 で claim と提示をやり直します。

| 環境変数 | 値 | 効果 |
|---|---|---|
| `SEMANTIC_ANALYZER_BACKEND` | 空 / `stub` | MockSemanticAnalyzer (決定論的、3 region 固定出力) |
| `SEMANTIC_ANALYZER_BACKEND` | `vision` | OpenCV YuNet の顔検出 + MSER (`analyzer_version` は `vision-opencv/v2-yunet`) |
| `SEMANTIC_ALLOW_UNKNOWN_AT_HIGH` | `true` | HIGH ティアのみ unknown_sensitive を unmask |

### 13.4 /provider §1.5 「分析を実行」パネル

[§11.3](data-user-vc-tiered-media.md#113-データを提供する-3-つの方法) でメディアをアップロードした直後に、`/provider` ページに **「1.5 意味的中間表現を確認」**
セクションが現れます（見出しの「§1.5」は `/provider` ページ内の番号で、本ページの節番号とは別です）。
Publish の前に、受信者からどう見えるかを試しに確認する（dry-run）ための UI です。

1. アップロード完了 → 「分析を実行」ボタンが有効化
2. ボタン押下 → `POST /semantic/analyze` で SIR を取得
3. 検出された `sensitive_regions` を赤い bbox で元画像に重ねて表示
4. 4 つのカード (anonymous / low / medium / high) で、各信頼度での見え方をプレビュー
   - granted_kinds, text_summary, ポリシーが許可した場合はマスク済画像を inline 表示
5. 提供者は実際の Publish の前に「medium の受信者には何が見えるか」を実機で確認可能

この確認により、アナライザの誤検知や過検出をイベント発行前に見つけられます。
Publish ボタンとは独立して動くので、確認だけして Publish せずにやり直すこともできます。

### 13.5 /viewer 🔬 トグル — 信頼度別レンダリング

受信側 `/viewer` の上部に **「🔬 意味的レンダリングを使う (実験)」** チェックボックスが
追加されます。OFF（既定）では [§10](data-user-vc-tiered-media.md#10-pwa-viewerスマホ--pc-共通-ux) と同じ従来の tier 投影で表示します。ON では次のように動作します。

1. ページ load 時に `/platform/data` の `allowed_views` から信頼度を導出
   ```
   video         → high
   image | image_redacted → medium
   description_* → low
   event のみ / 不明 → anonymous (fail-closed)
   ```
2. 画像を持つ各 row で `POST /semantic/render_url` を ViewerToken 付きで呼び (画像の無い Tier 1/0 の row は文字だけを表示)、サーバ側で画像の読み込み + analyze + policy + render を 1 往復で実行。信頼度はサーバ側でも同じ表から導出し、ページが送る値は使いません
3. 結果を表示:
   - `[<level>] kinds: redactedImage + textSummary + eventList`
   - 許可された image_b64 を inline `<img>` で展開
   - text_summary, event_list, audit_required バナー、policy rationale (debug)

トグル状態は localStorage に保存されるので、リロードしても選択が維持されます。
OFF のときの動作は従来と同じなので、§12 までの手順には影響しません。

### 13.6 fail-closed の設計箇所

| 箇所 | 振る舞い |
|---|---|
| `_coerce_trust_level()` | 不明な値 / None → ANONYMOUS |
| `TrustPolicyEngine.evaluate()` | `privacy_risk_score >= 0.9` で image kinds 剥奪 |
| `TrustPolicyEngine.evaluate_safe()` | 内部例外 → `allowed_outputs=frozenset()` (空) |
| `_compute_mask_plan()` | face/text/screen/whiteboard/document/id_card/name_tag/license_plate/`unknown_sensitive` を HIGH 以下でマスク (HIGH の `unknown_sensitive` だけは `SEMANTIC_ALLOW_UNKNOWN_AT_HIGH=true` で解除可) |
| `TrustAwareRenderer.render()` | ORIGINAL_FRAME に対して `trust_level in (OWNER, ADMIN)` を二重チェック |
| `_render_masked()` | cv2 / decode / encode 失敗 → text fallback |
| `SemanticIntermediateRepresentation.empty()` | `privacy_risk_score=1.0` でアナライザ失敗を fail-closed 状態として表現 |
| `/semantic/analyze` | 失敗時 `empty()` SIR を返す（raw bytes 一切返さない）|
| `/semantic/render_url` | media store に画像が無い → `empty()` SIR + text-only |

### 13.7 サーバ側監査ログ

`/semantic/render` および `/semantic/render_url` は、次のいずれかに当たる場合に
`audit_log` に行を追加します。

- ポリシーが `audit_required=True`（OWNER / ADMIN ティア）
- レンダラが実際に `image_bytes` を返した（信頼度問わず）

監査行に記録されるフィールド:

| フィールド | 値 |
|---|---|
| `ts` | UTC ISO8601 |
| `action` | `semantic/render` または `semantic/render_url` |
| `subject_did` | `sir.source_device_id` |
| `dataset_id` | `/semantic/render_url` では ViewerToken のデータセット、`/semantic/render` では空文字 |
| `purpose` | `semantic_render` |
| `reason` | `trust=<level>;kinds=<list>;image=yes|no;audit_required=<bool>;rationale=<policy>` |
| `message_hash` | `sir.frame_id` |
| `raw_topic` | `action` と同じ値 |
| `presentation_verified` | `owner_or_admin` または `policy_only` |

**記録しないもの**: 原フレームのバイト列、base64 化されたレンダリング画像、SIR から
派生する顔エンコーディング・人名等。`image_url` も監査行には入りません（監査行には URL を入れる項目がありません）。

`audit_required` が False で、画像も返さなかった呼び出しは、信頼度にかかわらず
audit テーブルに記録しません（audit テーブルの記録を「実際の開示」に絞るためです）。

### 13.8 API リファレンス

#### `POST /semantic/analyze`

- 入力: multipart `file` フィールド + `source_device_id` フォーム値
- 出力: SIR JSON (`{frame_id, source_device_id, captured_at, scene_summary,
  objects, people, sensitive_regions, events, privacy_risk_score, analyzer_version}`)
- セキュリティ: 入力バイト列を応答に含めません。アナライザ失敗時は
  `SemanticIntermediateRepresentation.empty()` を返します。

#### `POST /semantic/render`

- 認証: `Authorization: Bearer <SellerToken>`（無い・不正なら 401）。`/provider` が自分のアップロードを
  全ティアでプレビューするための API です。
- 入力: JSON `{trust_level?: string, sir: object, image_url?: string}`
- 出力: `{trust_level, granted_kinds[], text_summary, event_list[], rationale,
  audit_required, image_b64?, image_content_type?}`
- セキュリティ: `trust_level` が不明な場合は ANONYMOUS として扱います。`trust_level` が low 以下の呼び出しには image_b64 を付与しません。

#### `POST /semantic/render_url`

- 認証: `Authorization: Bearer <ViewerToken>`（無い・不正なら 401、別データセットのトークンなら 403）。
- 入力: JSON `{dataset_id: string, image_url: string, trust_level?: string, source_device_id?: string}`
- 出力: `/semantic/render` と同じ
- 信頼度: ViewerToken の `allowed_views` から §13.5 の表で決めます。`trust_level` を送ると、それより低い場合だけ使います。
  高い値を送っても上がりません。ViewerToken の `read_count` は増やしません。
- 動作: 画像の読み込み + analyze + render を 1 回の呼び出しで実行します。画像が無い、または analyze に
  失敗した場合は、`empty()` SIR を使って fail-closed で応答します。

どちらの API も `image_url` を HTTP では取得しません。パスが `/media/<sha256>.<jpg|jpeg|png|gif|webp>` の
URL だけを受け付け、publisher の media store から直接読みます（ホスト名は見ません）。それ以外の URL は
`400 image_url_not_local_media` になります。任意の URL を取りに行かせて内部のサービスに届かせる攻撃（SSRF）を防ぐためです。

### 13.9 既存 VLM tier (§12) との関係

| 観点 | §12 VLM tier | §13 semantic pipeline |
|---|---|---|
| 信頼度の決定方法 | `/marketplace/claim` の `data_user_attrs` から `allowed_views` を算出し、PurchaseViewerVC に書き込む | `allowed_views` から実行時に派生 + 既定は従来の動作 |
| 派生データの形式 | テキスト (description_full / summary) + 顔ブラー画像 | 構造化 SIR (bbox + sensitive_regions + events) |
| マスク粒度 | 顔のみ (`image_url_redacted`) | 顔 + テキスト + 画面 + 白板 + 書類 + 名札 + ID + プレート + unknown_sensitive |
| 受信側での切替 | claim の時点で固定 | `/viewer` トグルで実行時切替可能 |
| 失敗時 | `processing_warnings: ["vlm_unavailable"]` | `empty()` SIR + text-only fallback |
| 監査ログ | image_redactor / vlm_client 個別 | `/semantic/render*` の audit hook が一元的に記録 |

両者は併用できます。`/viewer` の 🔬 トグルは、§12 までの tier 投影をそのまま残し、
ON にしたときだけ semantic pipeline 経由の表示に切り替えます。

### 13.10 実機検証ログ

[§11.8](data-user-vc-tiered-media.md#118-実機検証ログ) / §12.10 と同じ形式で記録します。

| シナリオ | 環境 | 状態 | 確認したこと |
|---|---|---|---|
| **S1** /provider §1.5 panel | iPhone Safari (実画像) | **検証済 (2026-04-30)** | iPhone カメラ撮影画像をアップロード → §1.5 「分析を実行」 → analyzer=`vision-opencv`、`face` (conf 0.85) + `unknown_sensitive` (0.50) を検出、bbox 赤枠が画像上にオーバーレイ。`privacy_risk_score=0.90`、4-tier preview cards (anonymous / low / medium / high) もそれぞれの開示内容を表示。 |
| **S2** /viewer 🔬 toggle | iPhone Safari + Tier 3 の PurchaseViewerVC | **検証済 (2026-04-30)** | Tier 3 の PurchaseViewerVC (`PurchaseViewerVC.full`、tier=`event+image+video+image_redacted+description_full+...`) を発行し、iPhone Safari の /viewer で 1 行に対して 🔬 toggle を切替: **OFF** = 従来の表示で生写真 + `vlm_unavailable` 派生データ警告。**ON** = `/semantic/render_url` 経由で `derived trust level: high`、`[high] kinds: textSummary + eventList` (`privacy_risk_score` が 0.90 なので、§13.2 のとおり high でも画像は外れます)、「1人の人物 + 2件のセンシティブ領域」「person_detected: 1人の人物が検出された」を表示し、生写真は出さない（信頼度に応じた表示の切り替えを確認）。<br>[toggle ON](images/data-user-vc-tiered/semantic/S2-viewer-toggle-on.png) |
| **S3** OWNER tier audit log | publisher 単独 (curl) | **検証済 (2026-04-30)** | OWNER 信頼度で `/semantic/render_url` を呼ぶと image_b64 + 全 kinds が返り、`/audit/logs` に `semantic/render_url` 行が記録される (`trust=owner;kinds=textSummary+redactedImage+eventList+originalFrame+maskedVideoFrame+lowResolutionImage;image=yes;audit_required=True`)。この検証は認証を入れる前の実装で行いました。現在の `/semantic/render_url` は ViewerToken から信頼度を決めるため OWNER になりません。OWNER での描画は、SellerToken を付けた `/semantic/render` で確認します |
| **S4** Vision analyzer 顔検出 | publisher (`SEMANTIC_ANALYZER_BACKEND=vision`) | **検証済 (2026-04-30)** | 合成顔画像で `/semantic/analyze` を呼び出すと SIR に `face` (confidence 0.85, bbox: x=0.14, y=0.19, w=0.70, h=0.70) + `unknown_sensitive` (MSER 由来) が含まれる。privacy_risk_score=0.9 (face 0.4 + unknown 0.5)|
| **S5** Fail-closed: VisionAnalyzer cv2 不在 | publisher (`sys.modules['cv2']=None` simulate) | **検証済 (2026-04-30)** | container 内で cv2 / numpy を欠落させた状態で `VisionSemanticAnalyzer.analyze()` を呼ぶと `SemanticAnalyzerError("vision backend requires cv2 + numpy")` の例外が出て、ルートの処理は `SemanticIntermediateRepresentation.empty()` の SIR (objects=0, sensitive=0, events=0, **privacy_risk_score=1.0**) に切り替えます。trust=anonymous/low/medium/**high** すべて renderer が `high_risk_score(1.00)>=ceiling(0.9); image kinds dropped` の rationale で image を落とし、`textSummary + eventList` のみ返す。OWNER だけが、監査を記録する経路で画像を受け取ります (想定どおり)。 |

実装は
[Blockchain_IoT_Marketplace#49](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/49)
（パイプライン本体）、
[#50](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/50)
（/provider §1.5）、
[#51](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/51)
（/viewer 🔬）、
[#52](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/pull/52)
（audit hook）で行い、ユニットテストで確認済みです (#52 の時点で、リポジトリ全体の 190 件が pass)。

## 後片付け

このページで publisher に送った画像と動画は、publisher のデータ用のボリューム (`infra_publisher_data`) に保存されています。publisher が作った複製 (顔をぼかした画像や、C2PA の来歴のファイルなど) も、別の名前で保存されています。`docker compose ... down` ではボリュームが消えないので、publisher を止めても残ります。このボリュームには、ほかのページで使う発行者の鍵や同意の記録も入っているので、ボリュームごと消さないでください。

教材リポジトリのトップで、§12.2.1 で印を付けたあとに publisher が保存したファイルを消します。消す処理は publisher のコンテナの中で行うので、publisher を止める前に実行します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/media_cleanup.py --since-mark
```

```
[cleanup] deleted 3 files from iw3ip-publisher (2 media names checked)
```

数は、送った画像と動画の数で変わります。印を付ける前から publisher にあったファイルは、同じものを送り直した場合も消しません。`no mark` と表示された場合は、印を付けずに送っています。手元にある画像は `python3 examples/hands_on/media_cleanup.py <画像のパス>` で消せますが、publisher が作った複製は見つからないことがあります。

既定の fixture では、元の画像と動画 (同じバイト列なので名前は 1 つ) と、顔をぼかした複製が消えます。§13 で `/provider` ページから送った写真や録画も消えます。スマートフォンで撮った写真は、スマートフォンの中にも残るので、不要なら消します。

ここで終える場合は、`docker compose -f infra/docker-compose.yml --profile vlm down` で publisher と VLM を止めます。

## 次に進む

次は、2.5 の後半の [画像の来歴を証明する (C2PA / Stage P)](c2pa-provenance.md) です。画像に C2PA の来歴を付けて署名します。

- 先に [後片付け](#後片付け) のとおり、publisher に送った画像と動画を消します。
- 次のページは Python だけで動き、publisher と VLM を使いません。止めて構いません。
- その次の [来歴を publisher とチェーンにつなぐ (C2PA / Stage P の P1・P2)](c2pa-provenance-publisher.md) で、publisher を C2PA の設定で起動し直します。

前のページに戻る場合:

- 戻る: [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md) — §8〜§11（画像・動画の配信）
- 最初から: [信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md) — §0〜§7（DataUserVC の発行と tier による出し分け）
