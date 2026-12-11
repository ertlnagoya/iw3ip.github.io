# 信頼度に応じて見せる中身を変える (DataUserVC / Stage T)

受信者の信頼度 (DataUserVC) に応じて、見せる中身を Tier 3 / Tier 2 / Tier 1 の 3 段階に切り替えます。画像 / 動画の実体の配信（§8〜§11）は [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md) で、映像を意味的中間表現に変換し、受信者の信頼度に応じて出力を変えるレンダリング（trust-aware rendering、§12〜§13）は [意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md) で扱います。3 ページ全体で長めのハンズオンです。

> **やること**: 信頼度ごとに動画 / 画像 / イベントだけを出し分ける動作の確認
>
> **前提**: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md)、2.1 のどちらか 1 ページ ([検知イベントだけを共有する](webcam-event-sharing.md) か [防災イベントを共有する](environment-disaster.md)。このページは `possible_littering` のイベントを使うので、前者を読んでいると分かりやすいです)、[購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) の Step 7〜8 (PurchaseViewerVC の受け取りと提示)
>
> **起動しておくもの**: なし。§1 で publisher と mosquitto を起動します
>
> **使うもの**: PC + スマホ (iw3ip-wallet)
>
> **所要時間**: 約 60 分（続編の 2 ページは別に約 90 分と約 60〜90 分）

!!! note "このページの位置付け"
    - Part 2 の 2.5 の 1 ページ目です ([ハンズオン](index.md#25-信頼度に応じた段階アクセス-stage-t--p))。
    - 前のページ: [スマホアプリで購入から閲覧まで (Stage A)](marketplace-mobile-app.md)
    - 次のページ: [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md)

このハンズオンは、[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) と
[検知イベントだけを共有する](webcam-event-sharing.md) を踏まえ、
**データ受信者の信頼属性に応じてカメラ視野を 3 段階に絞る**流れを確認します。

設計の根拠は [段階アクセスの設計仕様](data-user-vc-tiered-spec.md) に
まとめています。先に読むと理解しやすくなります。

処理の流れは次のとおりです。

`DataUserVC 発行 -> /marketplace/claim (data_user_attrs) -> trustScore 算出 -> PurchaseViewerVC -> /platform/data に image/video が出る/出ない`

DataUserVC はウォレットに発行して中身を確かめるところまで行います。DataUserVC をウォレットから提示するための提示の条件 (presentation definition) は教材リポジトリにまだ無いため、このページでは DataUserVC と同じ属性を `/marketplace/claim` の `data_user_attrs` に直接渡して信頼度を決めます (§3)。

次の図は、このページで PC (curl とブラウザ) とスマホのウォレットが publisher とやり取りする順番です。

```mermaid
sequenceDiagram
  autonumber
  participant PC as PC<br>(curl / ブラウザ)
  participant P as publisher
  participant W as スマホのウォレット
  PC->>P: POST /marketplace/claim (data_user_attrs)
  P->>P: trustScore を計算し、allowed_views を claim に記録
  P-->>PC: claim_id、offer_url、deeplink
  W->>P: offer_url の QR を読み取る (OID4VCI)
  P-->>W: PurchaseViewerVC (allowed_views 入り)
  W->>P: /verifier/request の QR を読み取り、VC を提示 (OID4VP)
  P->>P: 提示を検証し、VC の allowed_views を持つ ViewerToken を発行 (ログに出力)
  PC->>P: GET /platform/data (Bearer ViewerToken)
  P-->>PC: allowed_views に無いキーを省いたイベントの行
```

閲覧できる範囲は 2 番目で決まり、PurchaseViewerVC と ViewerToken はその範囲を受け渡すだけです。そのため、ViewerToken を発行した後に `data_user_attrs` を変えても、発行済みの token には反映されません。

## 最短ルート

1. publisher を起動する
2. **DataUserVC** を 3 種類のプロファイルで発行する（gov-full / enterprise-access / low-deny）
3. `/marketplace/claim` を呼び出し（3a / 3b はプロファイルの属性を渡し、3c は属性なしで呼び出します）、deeplink に入った PurchaseViewerVC の種類 (`credential_configuration_ids`) を比較する
4. 画像・動画つきのイベントを 1 件流し、PurchaseViewerVC を提示して `/platform/data` の出力差を見る

## このページで分かること

- DataUserVC を発行する OID4VCI（VC の発行プロトコル）と、PurchaseViewerVC を提示する OID4VP（VC の提示プロトコル）の流れ
- `entityType / purpose / legalCompliance / dataHandlingPolicy / misuseRecord`
  の組み合わせで、判定 (`full / access / denied`) がどう変わるか
- `/platform/data` の出力に `image_cid` / `video_cid` が現れる / 消える条件

## つまずきやすい点

- `data_user_attrs` を省くと、既定で **`event` のみ**になります（image/video は出ません）
- score >= 80 でも、`entityType` が `Enterprise` のままでは **`full` になりません**
- ViewerToken の発行後に `data_user_attrs` を変えても、**発行済みの token には反映されません**

## 必要な環境 { #前提 }

- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) を一度動かしている
- 2.1 のどちらか 1 ページ ([検知イベントだけを共有する](webcam-event-sharing.md) か [防災イベントを共有する](environment-disaster.md)) を読んでいる。このページの例は `possible_littering` のイベントなので、前者を読んでいると分かりやすい
- [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) の Step 7〜8 で、PurchaseViewerVC をウォレットに受け取り、提示したことがある。このページの §3 と §4 は、Stage 5 で使った `/marketplace/claim` と PurchaseViewerVC を使います
- Docker / Docker Compose が使える
- `curl`, `jq` が使える

本ページのコマンド例は、教材リポジトリを `~/program/Blockchain_IoT_Marketplace` に clone した前提で示します。

- コマンド中の `$HOST_IP` と URL 中の `<HOST_IP>` は、PC の LAN IP を表します。使うターミナルごとに、最初に `export HOST_IP='<PC の LAN IP>'` を実行してください (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。ブラウザやスマホに入力する URL の `<HOST_IP>` は、同じ IP に置き換えます

## 0b. 実データ（画像 / 動画）統合の選び方

このハンズオンでは、画像 / 動画の実体を受信者に届ける方法を 3 種類用意しており、
本ページでは案 A / 案 B / 案 C と呼びます。学習のしやすさと実用性の両面から
**案 B**（publisher 内蔵の HTTP メディア・ゲートウェイ）を推奨します。実機で提供から
受信までを通して実行する（end-to-end）検証も、案 B で済んでいます。

| 案 | image / video の出処 | 実体取得 | 工数 | 用途 |
|---|---|---|---|---|
| A | プレースホルダ CID 文字列のみ | 不可 | 即時 | tier 投影の挙動だけ確認 |
| **B**（推奨） | publisher 配下 `/media/<sha256>.<ext>` 経由で配信 | ブラウザ / iPhone Safari でそのまま表示 | 同梱済み | デモ / ハンズオン |
| C | ローカル kubo IPFS daemon で content-addressed 配信 | publisher の `/ipfs/<cid>` リバースプロキシ + 任意の公開 gateway | 同梱済み（`--profile ipfs` で起動） | 本番に近い分散デモ |

表中の「tier 投影」は、受信者の Tier に応じて `/platform/data` の応答に含めるキーを
選別する処理を指します。

このページの §2〜§7 は基本フロー（DataUserVC + tier 投影）です。
**案 B の実データ統合は [§8](data-user-vc-tiered-media.md#8-実データ統合案-bhttp-メディアゲートウェイ)**、**案 C の IPFS 統合は [§9](data-user-vc-tiered-media.md#9-案-cローカル-kubo-ipfs-daemon-で分散配信)** で扱います。
案 C は案 B の機能をすべて含みます。`/media/upload` のレスポンスに `cid` が増えるだけなので、
provider 側スクリプトは変更せずに使えます。

## 1. サービス起動

```bash
cd ~/program/Blockchain_IoT_Marketplace
git pull --ff-only
docker compose -f infra/docker-compose.yml up --build -d publisher mosquitto
```

このページでは `/marketplace/claim` を curl で直接呼び出すので、bridge と Hardhat は起動しません。

ヘルスチェック:

```bash
curl -s localhost:8080/health | jq .
curl -s localhost:8080/.well-known/openid-credential-issuer \
  | jq '.credential_configurations_supported | keys'
```

期待する出力:

```text
[
  "ConsentVC",
  "DataUserVC",
  "PurchaseViewerVC",
  "PurchaseViewerVC.access",
  "PurchaseViewerVC.event",
  "PurchaseViewerVC.full",
  "SellerVC",
  "ServiceVC",
  "ViewerVC"
]
```

`DataUserVC` がリストに出ていれば、起動は完了です。

## 2. 3 種類の DataUserVC オファーを作る

DataUserVC の発行ページを PC のブラウザで開きます。表示された QR コードをスマホのウォレットで読み取り、DataUserVC として保存します。3 つのプロファイルそれぞれについて行います。

### 2a. Tier 3（full）プロファイル — 政府機関 + 犯罪捜査 + ISO27001

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=GovernmentOrganization&purpose=CrimeSearch&legal_compliance=true&data_handling_policy=ISO27001&misuse_record=false
```

### 2b. Tier 2（access）プロファイル — 企業 + 研究 + ISO27001

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=Enterprise&purpose=Research&legal_compliance=true&data_handling_policy=ISO27001&misuse_record=false
```

### 2c. Tier 1（denied）プロファイル — 企業 + 研究 + ポリシーなし + 濫用記録あり

```
http://<HOST_IP>:8080/issuer/offer?type=DataUserVC&entity_type=Enterprise&purpose=Research&legal_compliance=false&data_handling_policy=Other&misuse_record=true
```

このプロファイルの trustScore は 25 で、判定は `denied` です。`denied` は trustScore による判定の名前です。現在の実装では、判定が `denied` でも購入の申告 (`/marketplace/claim`) は拒否されません。イベントだけを閲覧できる PurchaseViewerVC (`PurchaseViewerVC.event`) が発行され、画像・動画・説明文は応答に含まれません。

!!! note "§12 で VLM を有効にすると、Tier の番号の意味が変わります"
    このページの Tier 1 は、イベントだけを閲覧できる段階です (判定が `denied` のとき、または `data_user_attrs` を省いたとき)。
    [意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md) の §12 で VLM を有効にすると、trustScore 50〜59 に新しい Tier 1 (`summary`、要約文だけ) が加わります。
    そのとき、このページの Tier 1 (`denied`、イベントだけ) は Tier 0 と呼びます。

## 3. /marketplace/claim を 3 通り呼び出す

`/marketplace/claim` は、購入が成立したことを publisher に伝える API です。通常は bridge が購入のイベントを検知して呼び出しますが、ここでは tier の違いだけを確認するため、curl で直接呼び出します。`data_user_attrs` に DataUserVC と同じ属性を渡すと、publisher が trustScore を計算し、その購入で閲覧できる範囲を決めます。

次の図は、publisher が `data_user_attrs` から PurchaseViewerVC の種類を決める手順です。

```mermaid
flowchart TB
  A{"data_user_attrs<br>がある?"}
  S["5 つの属性の点数を合計<br>(trustScore)"]
  F{"trustScore #gt;= 80 かつ<br>entityType が<br>GovernmentOrganization か Police?"}
  G{"trustScore #gt;= 60?"}
  FULL["full<br>PurchaseViewerVC.full<br>event / image / video"]
  ACC["access<br>PurchaseViewerVC.access<br>event / image"]
  EV["denied または属性なし<br>PurchaseViewerVC.event<br>event のみ"]
  A -->|"はい"| S --> F
  A -->|"いいえ"| EV
  F -->|"はい"| FULL
  F -->|"いいえ"| G
  G -->|"はい"| ACC
  G -->|"いいえ"| EV
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class FULL,ACC allow
  class EV deny
```

trustScore が 80 以上でも、entityType が `Enterprise` なら 2 つ目の判定に進み、`access` になります。点数の内訳は [段階アクセスの設計仕様](data-user-vc-tiered-spec.md) にあります。

`merchandise_address`、`buyer_eth_addr`、`tx_hash`、`dataset_id` の 4 つは必須です。ここでは実際の購入を伴わないので、`tx_hash` には呼び出しごとに異なる任意の文字列を入れます (同じ `tx_hash` で再度呼ぶと、前回と同じ claim が返ります)。

### 3a. Tier 3 — 動画まで開く

```bash
curl -s -X POST localhost:8080/marketplace/claim \
  -H 'content-type: application/json' \
  -d '{
    "merchandise_address": "0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9",
    "buyer_eth_addr": "0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC",
    "tx_hash": "0xdemo-tier3",
    "dataset_id": "home/event/possible_littering",
    "data_user_attrs": {
      "entityType": "GovernmentOrganization",
      "purpose": "CrimeSearch",
      "legalCompliance": true,
      "dataHandlingPolicy": "ISO27001",
      "misuseRecord": false
    }
  }' | tee /tmp/claim.json | jq '{claim_id, offer_url}'
```

応答には `claim_id`、`offer_url` (PurchaseViewerVC の発行ページ)、`deeplink` が含まれます。決まった tier は、発行される PurchaseViewerVC の種類として deeplink に入っています。次のコマンドで取り出せます。

```bash
jq -r .deeplink /tmp/claim.json \
  | python3 -c "import sys,json,urllib.parse; print(json.loads(urllib.parse.unquote(sys.stdin.read().split('credential_offer=',1)[1]))['credential_configuration_ids'])"
```

期待する出力:

```text
['PurchaseViewerVC.full']
```

| 種類 | 閲覧できる範囲 (`allowed_views`) | trustScore |
|---|---|---|
| `PurchaseViewerVC.full` | `event` / `image` / `video` | 80 以上で、政府機関など |
| `PurchaseViewerVC.access` | `event` / `image` | 60 以上 |
| `PurchaseViewerVC.event` | `event` のみ | 上記以外 (判定は `denied`)、または `data_user_attrs` なし |

### 3b. Tier 2 — 画像まで

3a のコマンドの `data_user_attrs` で、`entityType` を `Enterprise`、`purpose` を `Research` に、`tx_hash` を `0xdemo-tier2` に変えて実行します。deeplink の種類は `['PurchaseViewerVC.access']` になります。このプロファイルの trustScore は 75 です (20 + 15 + 15 + 15 + 10)。trustScore は claim の応答には含まれません。発行された PurchaseViewerVC の `trust_score` クレームに入ります。

### 3c. Tier 1 — `data_user_attrs` を省く既定値

```bash
curl -s -X POST localhost:8080/marketplace/claim \
  -H 'content-type: application/json' \
  -d '{
    "merchandise_address": "0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9",
    "buyer_eth_addr": "0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC",
    "tx_hash": "0xdemo-tier1",
    "dataset_id": "home/event/possible_littering"
  }' | tee /tmp/claim.json | jq '{claim_id, offer_url}'
```

deeplink の種類は `['PurchaseViewerVC.event']` になります。2c のプロファイルの属性 (trustScore 25、判定 `denied`) を `data_user_attrs` に渡しても、同じ `PurchaseViewerVC.event` になります。

## 4. PurchaseViewerVC を発行 → 提示 → /platform/data

### 4a. 画像・動画つきのイベントを 1 件流す

`/platform/data` が返すのは、publisher が受け取ったイベントの行です。まだ 1 件も流していないと、どの Tier でも `rows` が空になり、差が見えません。先に同意 (ConsentVC) を登録し、`image_cid` / `video_cid` を含むイベントを 1 件流します。ここでは案 A のとおり、CID はプレースホルダの文字列です。

```bash
cd ~/program/Blockchain_IoT_Marketplace
curl -s -X POST localhost:8080/consents \
  -H 'content-type: application/json' \
  -d @examples/consent_possible_littering.json | jq .

curl -s -X POST localhost:8080/simulate/publish \
  -H 'content-type: application/json' \
  -d '{
    "topic": "homeassistant/event/possible_littering",
    "purpose": "community_cleaning",
    "payload": {
      "event_type": "possible_littering",
      "data": {"camera_id": "webcam-401", "object_class": "bottle", "confidence": 0.87},
      "image_cid": "QmDemoImage",
      "video_cid": "QmDemoVideo",
      "video_duration_sec": 12,
      "ts": "'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'",
      "source": "edge_inference"
    }
  }' | jq .
```

2 つ目の応答が `"status": "allowed"` と `"dataset_id": "home/event/possible_littering"` なら成功です。`denied` の場合は、同意の登録を確認します。

応答の `subject_did` が `did:example:ha-demo-park-community` になることがあります。前のページ ([HA デモ](ha-demo-simulator.md) など) で登録した同意が残っていて、そちらが一致したためです。このページの確認には影響しません。

イベントの行は publisher のメモリにだけ保存されます。publisher を再起動すると消えるので、そのときはこの手順をやり直します。画像・動画の実体をアップロードして流す方法（`provider_with_media.py`）は [§8](data-user-vc-tiered-media.md#8-実データ統合案-bhttp-メディアゲートウェイ) で扱います。

### 4b. PurchaseViewerVC を受け取って提示する

§3 の応答の `offer_url` (ホスト名の部分を `<HOST_IP>` に置き換えます) を PC のブラウザで開き、QR コードをウォレットで読み取って、各 claim の PurchaseViewerVC を受け取ります。ウォレットには tier ごとに別のカードとして表示されます (古い publisher のままだと 3 枚とも同じ名前になるので、§1 のとおり `git pull` して `--build` で起動し直します)。その後、PC のブラウザで次の URL を開き、表示された QR コードをウォレットで読み取って、確かめたい tier のカードを提示します。[購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) の Step 8 と同じ操作ですが、データセットは `home/event/possible_littering` です。

```
http://<HOST_IP>:8080/verifier/request?dataset_id=home/event/possible_littering&vc_kind=PurchaseViewerVC
```

提示が受理されると ViewerToken が発行されます。この ViewerToken で `/platform/data` を
呼び出すと、プロファイルごとに次の差が出ます。

| プロファイル | `event` | `image_cid` | `video_cid` |
|---|---|---|---|
| 3a Tier 3 (gov full) | あり | あり | あり |
| 3b Tier 2 (enterprise) | あり | あり | **なし** |
| 3c Tier 1 (default) | あり | **なし** | **なし** |

ViewerToken は publisher のログに出ます。提示の直後に次のコマンドで取り出します。

```bash
docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep viewer_token_issued | tail -n 1
```

publisher のログは 1 行が 1 つの JSON で、目的の文字列は `"message"` の値に入っています。行頭の `iw3ip-publisher  |` は、docker compose が付けるコンテナ名です。

期待する出力:

```text
iw3ip-publisher  | {"ts": "...", "level": "INFO", "logger": "publisher.app.ssi.verifier_routes", "message": "viewer_token_issued vc_kind=PurchaseViewerVC jti=... token=<ViewerToken> dataset=home/event/possible_littering ttl=60s views=event+image+video"}
```

`token=` の値をシェル変数 `VIEWER_TOKEN` に入れて、次を実行します。ViewerToken の有効期間は 60 秒なので、取り出したらすぐに使います。期限が切れたら、もう一度提示します。

```bash
export VIEWER_TOKEN='<token= の値>'
curl -s -H "authorization: Bearer $VIEWER_TOKEN" \
     'localhost:8080/platform/data?dataset_id=home/event/possible_littering' | jq .
```

Tier 2 / Tier 1 では、`image_cid` / `video_cid` のキー自体が応答に含まれないことを
確認します（値が `null` になるのではなく、キーごと省かれます）。

## 5. 監査ログ

```bash
curl -s 'localhost:8080/audit/logs?limit=100' \
  | jq '[.[] | select(.raw_topic | IN("marketplace/claim", "marketplace/issued", "oid4vp/response", "platform/data"))]
        | reverse | .[] | {ts, raw_topic, action, reason}'
```

`/audit/logs` は新しい行から順に返します。このコマンドは、このページに関係する 4 種類の行だけを選び、古い順に並べ替えて表示します。

1 つの Tier について、上から `marketplace/claim`（claim の受付）、`marketplace/issued`（PurchaseViewerVC の発行）、`oid4vp/response`（提示の検証）、`platform/data`（データの読み出し）の順に並ぶことを確認します。

3 つの Tier を続けて試した場合、行は Tier ごとにまとまらず、混ざって並びます。§3 と §4 の順に進めると、`marketplace/claim` が 3 行、`marketplace/issued` が 3 行続き、そのあとに `oid4vp/response` と `platform/data` が提示ごとに並びます。`marketplace/claim` と `marketplace/issued` の行は、`reason` の claim ID (`claim_received:<claim_id>` と `eth_did_bound:claim=<claim_id>`) で §3 の応答の `claim_id` と対応させます。`platform/data` の行は、`reason` の `views=` (`event+image+video` など) で Tier を見分けます。

## 6. テストで突き合わせ

Python 3.11 以上が必要です。`python3 --version` が 3.11 より古い場合は、下の `python3 -m venv` を `python3.11 -m venv` のようにバージョンを指定して実行します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn pydantic pydantic-settings httpx paho-mqtt \
  cryptography python-multipart "qrcode[pil]" pytest
python -m pytest tests/test_data_user_vc_tiered.py -v
```

このファイルには 42 個のテストがあります。そのうち trustScore を計算する関数を調べる最初の 4 個のテスト（`test_trust_` で始まるもの。GovernmentOrganization / Enterprise / 低スコア / score>=80 でも entity が違うと full にならない）は、`trust_score.py` が返す trustScore と判定を、スマートコントラクト `DataUserVerifier.sol` の重みに合わせて手で書いた期待値と比べます。テストは `DataUserVerifier.sol` 自体を読み込んだり実行したりしないので、コントラクトの重みを変えたときは、`trust_score.py` とテストの期待値も合わせて直す必要があります。

## 7. 実機検証で観測した値

iPhone のウォレット（iw3ip-wallet。Sphereon mobile-wallet の fork）で一連の流れを
通して実行すると、3 つの Tier それぞれで次の値が
ViewerToken の発行ログ（`viewer_token_issued ... views=...`）と
`/platform/data` の応答に出ます。

| Tier | DataUserVC profile | trust_score | views | image_cid | video_cid | video_duration_sec |
|---|---|---|---|---|---|---|
| **3** gov | gov + crime + ISO27001 | 80 | `event+image+video` | あり | あり | あり |
| **2** ent | enterprise + research + ISO27001 | 75 | `event+image` | あり | **なし** | **なし** |
| **1** low | `data_user_attrs` 省略 | 0 (属性なしの既定値) | `event` | **なし** | **なし** | **なし** |

ウォレットでは Tier 別に **3 種類の異なる表示名**で `PurchaseViewerVC` が
並びます（`PurchaseViewerVC.full / .access / .event`）。VCT（VC の種類を表す識別子）は
同じでも display name が異なるため、ユーザはどのカードがどの Tier かを
区別できます。

!!! tip "実機検証で詰まったところ"
    実機で初めて試すと、次の症状が出ることがあります。いずれも教材リポジトリの
    2 つのブランチ（`fix/stage-t-purchase-viewer-binding`、
    `feat/stage-t-tier-display-and-projection`）で修正済みなので、最新の `main` を
    使えば発生しません。

    - ウォレットに「No Available Credential」と表示される。PurchaseViewerVC の
      plain claims に `subject_id` が必要でした（修正済み）
    - 3 枚の VC を見分けられない。Tier ごとに `credential_configuration_id` を分け、
      `display.name` が変わるようにしました（修正済み）
    - `/simulate/publish` で `image_cid` を渡しても `/platform/data` の応答に出ない。
      pipeline が `image_cid` を payload の最上位（top-level）に移すようにしました（修正済み）
    - 修正後は、§4b のように `/issuer/offer?claim_id=...` (`offer_url`) を開くと、
      claim と同じ tier のカードを受け取れます。`/marketplace/claim` の応答の `deeplink` は、
      既定の設定 (`SSI_ISSUER_BASE_URL` が publisher の内部の名前) では、claim を送ったときのホストを接続先に使います。このページのように `localhost` に送った claim の
      `deeplink` はスマホから届かないので、`offer_url` を使います。bridge を `BRIDGE_PUBLIC_PUBLISHER_URL=http://<HOST_IP>:8080` で起動した場合は、bridge がこの URL を publisher に伝えるので、`deeplink` も使えます

## 次に進む

次は、続きの [画像・動画を段階アクセスで配信する (DataUserVC / Stage T)](data-user-vc-tiered-media.md) です。§8〜§11 で、画像と動画の実体を配ります。

- publisher と mosquitto は、動かしたままにします。次のページは、このページの publisher をそのまま使います。
- §4a で登録した同意は publisher のボリュームに残るので、登録し直す必要はありません。

このほかの関連ページ:

- [意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md) — 続きの §12〜§13（VLM による意味レベルの段階化、意味的中間表現）
- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) — Part 2 で使う wallet (`iw3ip-wallet`) を立ち上げる
- [段階アクセスの設計仕様](data-user-vc-tiered-spec.md) — 設計根拠
- [検知イベントだけを共有する](webcam-event-sharing.md) — イベントを条件付きで共有する
