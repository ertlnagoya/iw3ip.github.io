# ServiceVC で書いたデータを PurchaseViewerVC で読み出す (Stage 6)

Stage 1〜5 の総合演習です。Seller が ServiceVC で書き込んだデータを Buyer が PurchaseViewerVC で読み出すシナリオを 1 セッションで通します。

> **やること**: 1 つの dataset について、ServiceVC での書き込みと PurchaseViewerVC での読み出しをつなぐ
>
> **前提**: [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) と [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) を通していること
>
> **起動しておくもの**: なし。Step E0 で Hardhat ノード、publisher、bridge、iot-market-ui を起動します。Stage 5 の iot-market-ui と Metro が動いていれば、そのまま使います
>
> **使うもの**: PC + MetaMask + スマホ (iw3ip-wallet)
>
> **所要時間**: 約 90 分

!!! note "このページの位置付け"
    - Part 2 の 2.4 の 2 ページ目です ([ハンズオン](index.md#24-マーケットプレイス--ウォレット-v2-経路))。
    - 前のページ: [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md)
    - 次のページ: [出品者の身元を裏付ける (Seller VC / Stage 7)](marketplace-seller-vc.md)

!!! abstract "Stage 1〜5 の総合演習"
    Seller が **ServiceVC** で連続書き込みしたデータを、Buyer が
    **PurchaseViewerVC** で読み出す、というシナリオを 1 セッションで
    通します。バックエンドは Stage 1〜5 のものに、dataset_id を Merchandise の
    `additionalInfo` から動的に取得する変更 (本サイトでは Stage 6 case B と呼びます) を加えたものです。

!!! tip "dataset の選択"
    この補足は任意です。初めてのときは読み飛ばして構いません。
    例は `home/env/temperature` ですが、Step E0 で実行する deploy script で
    `home/event/possible_littering` と `home/event/flood_risk_high` の
    Merchandise も同時に作られます。ServiceVC / PurchaseViewerVC の PD が
    あるのは、Stage 0 の 2 つのイベントのうち `possible_littering` だけなので、Stage 0 と同じイベント形式で
    Service ingest → Purchase → Viewer 取得を通すときは `possible_littering`
    (Merchandise #2) を使ってください。

## 目的

- **ServiceVC** での書き込みと **PurchaseViewerVC** での読み出しが
  **1 つの dataset を介してつながる**ことを確認する。Stage 1 (ConsentVC) と
  Stage 3 (ViewerVC) の流れの上に組み立てた演習で、このページの手順で使う VC は
  ServiceVC と PurchaseViewerVC の 2 種類です (出品者の身元を扱う SellerVC は
  [Stage 7](marketplace-seller-vc.md) で扱う)
- on-chain 支払い (MetaMask) と off-chain 認可 (VC) の **役割分担**を
  一連の流れで理解する
- audit log のつながりを読む: ETH 鍵と did:jwk の対応 (eth_did_bound) と、
  dataset_id を介した seller の書き込みと buyer の読み出しのつながりを追える

## このページで分かること

- ServiceVC で書き込んだデータを **同じ dataset の PurchaseViewerVC で
  正しく読み出せる**こと (Stage 4 prep × Stage 5 の連結)
- Stage 6 case B により Merchandise が **on-chain で dataset_id を保持**し、
  bridge / iot-market-ui がハードコードなしで dataset を解決すること
- 1 つの dataset について残る audit log のつながり

## 全体像

```mermaid
flowchart TB
  SELLER["Seller"]
  S1["wallet で ServiceVC 提示<br>→ ServiceToken (1h)"]
  S2["POST /platform/ingest x N<br>→ app.state.ingested 蓄積"]
  BUYER["Buyer"]
  BL["bridge listener"]
  PUB["publisher"]
  W["iw3ip-wallet"]
  GET["GET /platform/data?merchandise=&lt;addr&gt;"]
  SELLER --> S1 --> S2
  BUYER -->|"MetaMask で Merchandise.purchase()<br>→ Purchase event"| BL
  BL -->|"Merchandise.additionalInfo から<br>dataset_id を解決<br>POST /marketplace/claim"| PUB
  PUB -->|"PurchaseViewerVC offer"| W
  W -->|"OID4VCI 受領 → eth↔did 紐付け<br>OID4VP 提示 → ViewerToken"| GET
  S2 -.->|"Seller が書いた N 件が Buyer に届く"| GET
```

## 必要な環境 { #前提 }

- [Stage 1](ha-ssi-wallet.md) / [Stage 3](ha-ssi-viewer.md) /
  [Stage 4 prep](ha-ssi-service.md) / [Stage 5](marketplace-vc-bridge.md)
  を一通り通している
- Stage 5 の Hardhat ノードは Step E0 で起動し直す (publisher と iot-market-ui は E0 で起動し、bridge と publisher は E0 で作り直す)
- コマンド中の `$HOST_IP` と URL 中の `<HOST_IP>` は、PC の LAN IP を表します。使うターミナルごとに、最初に `export HOST_IP='<PC の LAN IP>'` を実行してください (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。ブラウザやスマホに入力する URL の `<HOST_IP>` は、同じ IP に置き換えます
- 教材リポジトリは `~/program/Blockchain_IoT_Marketplace`、ウォレットは `~/program/iw3ip-wallet` に clone した前提で、Mac と iPhone を使う手順を示します
- このハンズオンでは **同一 iPhone wallet が 1 人で 2 役 (seller + buyer)**
  を兼ねます (実運用の seller / buyer 分離は将来課題)

---

## Step E0. 前提環境の起動 (Stage 5 と共通)

Stage 5 の Hardhat ノードが動いていれば、先にターミナル A の Hardhat ノードを Ctrl+C で止めてください。古いノードが 8545 番を使ったままだと新しいノードが起動できず、デプロイが古いチェーンに入って、Step E2 の表とアドレスが合わなくなります。

ターミナル A で Hardhat ノードを起動し、動かしたままにします (止めるときは Ctrl+C)。

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
git checkout main && git pull --ff-only
npx hardhat node --hostname 0.0.0.0
```

`Started HTTP and WebSocket JSON-RPC server` が表示されたら、ターミナル B で続けます。まず、Merchandise が dataset_id を additionalInfo に持つ最新版をデプロイします。

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat run scripts/deployMerchandiseWithIoTMarket.ts --network localhost
```

出力の IoTMarket のアドレス (`0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512`) と、Merchandise #0〜#4 のアドレスをメモします。

次に、buyer (Account #2) の PubKey を登録するため、Hardhat のコンソールを開きます。

```bash
npx hardhat console --network localhost
```

コンソールが開いたら、次を貼り付けます。

```javascript
const [_, __, buyer] = await ethers.getSigners();
const pk = await ethers.getContractAt("PubKey", "0x5FbDB2315678afecb367f032d93F642f64180aa3", buyer);
await (await pk.registerKey("[handson]")).wait();
.exit   // コンソールを抜けてシェルに戻る
```

続けて、同じターミナル B で publisher と bridge を起動します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet --profile mv-bridge up --build -d
```

Hardhat を起動し直したので、bridge と publisher を作り直します。bridge は起動時のブロック番号から監視します。publisher は前のチェーンの購入の申告をメモリに持っていて、作り直さないと、同じ取引 ID の購入に使用済みのコードを返してしまいます。作り直したら、bridge が起動するまで数秒待ってから、bridge のログを確認します。

```bash
docker compose -f infra/docker-compose.yml --profile mv-bridge up -d --force-recreate publisher bridge
sleep 5
docker logs iw3ip-mv-bridge 2>&1 | tail -5
```

期待する出力:

```text
bridge: listening to 5 merchandise(s)
bridge: starting poll from block <現在のブロック番号>
bridge: started rpc=http://host.docker.internal:8545 market=0xe7f1725... publisher=http://publisher:8080
```

iot-market-ui は別のターミナルで起動します (Stage 5 のターミナル D で動いていれば、そのまま使えるので不要です)。

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market-ui
npm run dev -- --host 0.0.0.0 --port 5173
```

Hardhat を起動し直したので、MetaMask を使う場合は Settings → Advanced → **「Clear activity tab data」** (または **「Reset Account」**) で、古いチェーンの nonce を消しておいてください。

詰まったら [Stage 5 ハンズオンのトラブルシューティング](marketplace-vc-bridge.md#トラブルシューティング) を参照してください。

---

## Step E1. Seller フェーズ — ServiceVC で連続書き込み

### 何を確認するか
- 1 つの ServiceVC を提示するだけで **複数件**の ingest が通る
- 書き込まれた dataset (`home/env/temperature`) は後で buyer が読む対象

### 操作

PC ブラウザ (Mac) で:

```
http://<HOST_IP>:8080/issuer/offer?type=ServiceVC&dataset_id=home/env/temperature&purpose=write_continuous
```

QR を表示 → iPhone wallet で読み取り → **「IW3IP サービスクレデンシャル」(英語表示では「IW3IP Service Credential」) を承認**。

そのまま提示:

```
http://<HOST_IP>:8080/verifier/request?dataset_id=home/env/temperature&vc_kind=ServiceVC
```

QR → wallet で **ServiceVC を選択**して提示。

### token 取り出し → 5 件の連続 ingest

```bash
PUB=$(docker ps -qf name=publisher)
SERVICE=$(docker logs $PUB 2>&1 | grep "service_token_issued" | tail -1 | sed -E 's/.*token=([^ ]+).*/\1/')

for i in 1 2 3 4 5; do
  curl -s -X POST http://$HOST_IP:8080/platform/ingest \
    -H "Authorization: Bearer $SERVICE" \
    -H "Content-Type: application/json" \
    -d "{\"dataset_id\":\"home/env/temperature\",\"value\":$((30 + i))}" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print('iter',$i,d)"
done
```

### 期待出力

```text
iter 1 {'status': 'received', 'count': N}
iter 2 {'status': 'received', 'count': N+1}
iter 3 {'status': 'received', 'count': N+2}
iter 4 {'status': 'received', 'count': N+3}
iter 5 {'status': 'received', 'count': N+4}
```

`N` は、この書き込みの前に publisher が受け取っていた行の数に 1 を足した値です。publisher を作り直した直後なら `N` は 1 になります。

これで `home/env/temperature` に **値 31〜35** の 5 件が seller 役として蓄積されました。

---

## Step E2. Buyer フェーズ — Merchandise を購入

### 何を確認するか
- Stage 6 case B により、Merchandise の `additionalInfo` に書かれた
  `dataset_id` を bridge が **on-chain から自動取得**する
- 5 つの Merchandise は dataset が異なる (温度 / ポイ捨て / 洪水)。このハンズオン
  では温度の Merchandise を選ぶ

### Merchandise 一覧の dataset

| Merchandise | アドレス | dataset_id |
|---|---|---|
| #0 | `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` | `home/env/temperature` |
| #1 | `0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9` | `home/env/temperature` |
| #2 | `0x0165878A594ca255338adfa4d48449f69242Eb8F` | `home/event/possible_littering` |
| #3 | `0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6` | `home/env/temperature` |
| #4 | `0x610178dA211FEF7D417bC0e6FeD39F05609AD788` | `home/event/flood_risk_high` |

(値は決定的にデプロイされるので毎回固定)

ServiceVC で書き込んだ温度データを読みたいので、未購入の **温度 Merchandise** を選択 (例: `#3`)。

### 操作 (Hardhat console を使う)

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat console --network localhost
```

```javascript
const [_, __, buyer] = await ethers.getSigners();
const merch = await ethers.getContractAt(
  "Merchandise",
  "0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6",   // Merchandise #3
  buyer
);
const tx = await merch.purchase({ value: await merch.getPrice() });
const r = await tx.wait();
console.log("tx hash:", r.hash, "status:", r.status);
.exit   // コンソールを抜けてシェルに戻る
```

→ `tx hash: 0x...`, `status: 1`

### 期待: bridge が dataset_id を on-chain から解決

```bash
docker logs iw3ip-mv-bridge 2>&1 | grep "Purchase event" | tail -1
```

→ ログに **`dataset=home/env/temperature`** が含まれる:

```
bridge: Purchase event from 0x2279B7A0... buyer=0x3C44... dataset=home/env/temperature tx=0x...
```

bridge は、Merchandise に `dataset_id` が無いときは既定値の `home/env/temperature` を使います。温度の Merchandise では既定値と同じ値になるので、このログだけでは見分けられません。on-chain から読んでいることは、ブラウザで `http://<HOST_IP>:5173/merchandise/0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6` を開き、商品の情報に `dataset_id: home/env/temperature` (on-chain の `additionalInfo`) が表示されることで確かめます。

```bash
docker logs iw3ip-mv-bridge 2>&1 | grep "claim ok" | tail -1
```

期待する出力:

```text
bridge: claim ok jti=<claim_id> deeplink=openid-credential-offer://?credential_offer=...
```

この行の `deeplink=` 以降を、Step E3 で取り出して QR にします。

---

## Step E3. Buyer フェーズ — PurchaseViewerVC 受領

### 何を確認するか
- Stage 5 と同じ受領手順だが、対象 dataset が **seller の書き込み先と一致**している

```bash
DEEPLINK=$(docker logs iw3ip-mv-bridge 2>&1 | grep "claim ok" | tail -1 | sed -E 's/.*deeplink=//')
ENCODED=$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" "$DEEPLINK")
open "https://api.qrserver.com/v1/create-qr-code/?size=400x400&data=$ENCODED"
```

`open` は macOS のコマンドです。Linux では `xdg-open`、Windows (WSL) では `explorer.exe` に読み替えるか、表示された URL をブラウザに貼り付けてください。

iPhone wallet で QR を読み取り、「IW3IP 購入閲覧（Tier 1 / イベントのみ）」(英語表示では「IW3IP Purchase Viewer (Event-only)」) を承認します。上のコマンドは deeplink を外部の QR 生成サービスに送るため、ローカルのハンズオン環境以外では使わないでください。

VC claims に `dataset_id: home/env/temperature` が入っていることを wallet で確認。

deeplink に含まれるコードの有効期限は、購入の申告から 30 分です。Step E2 の購入から 30 分以内に wallet で受け取ってください。期限が切れて publisher の `/issuer/token` が `400 invalid_grant` を返したときは、[Stage 5 のトラブルシューティング](marketplace-vc-bridge.md#トラブルシューティング) の F のとおり、まだ買っていない温度の Merchandise (#0 か #1) を Step E2 の手順で買い直し、Step E4 の `MERCHANDISE` もそのアドレスに置き換えます。

audit:
```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=3" | python3 -m json.tool | grep eth_did_bound
```
→ `eth_did_bound:claim=...:eth=0x3C44...:tx=0x...`

---

## Step E4. Buyer フェーズ — ViewerToken 取得 + データ取得

### 何を確認するか
- PurchaseViewerVC を提示すると ViewerToken が出る (Stage 5)
- `merchandise=<addr>` で取得すると、bridge が解決した dataset_id 経由で
  **Step E1 で seller が書いた値 31〜35 が読める**
- これが Stage 6 で確認したい点

### 操作

PC ブラウザで提示要求:

```
http://<HOST_IP>:8080/verifier/request?dataset_id=home/env/temperature&vc_kind=PurchaseViewerVC
```

QR → wallet で **PurchaseViewerVC** (ServiceVC や ViewerVC と間違えないこと) を選んで提示。

Stage 5 で受け取った PurchaseViewerVC も残っているため、wallet には PurchaseViewerVC が 2 枚並びます。Step E3 で受け取った新しい方を選びます。読み出しの可否は VC の `dataset_id` で決まるので、Stage 5 の VC も `dataset_id` が `home/env/temperature` であれば、どちらを提示しても同じ結果になります。

ViewerToken の有効期限は 60 秒です。提示したらすぐに次のコマンドを実行し、`viewer_token_expired` が出たら提示からやり直してください。1 行目は、Step E1 と別のターミナルで実行する場合に必要です。

```bash
PUB=$(docker ps -qf name=publisher)
TOKEN=$(docker logs $PUB 2>&1 | grep "viewer_token_issued vc_kind=PurchaseViewerVC" | tail -1 | sed -E 's/.*token=([^ ]+).*/\1/')
echo "TOKEN=$TOKEN"

MERCHANDISE=0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST_IP:8080/platform/data?merchandise=$MERCHANDISE" | python3 -m json.tool
```

### 期待出力

```json
{
    "dataset_id": "home/env/temperature",
    "count": 5,
    "read_count": 1,
    "seller_did": "unknown",
    "allowed_views": [
        "event"
    ],
    "rows": [
        {
            "dataset_id": "home/env/temperature",
            "value": 31
        },
        {
            "dataset_id": "home/env/temperature",
            "value": 32
        },
        {
            "dataset_id": "home/env/temperature",
            "value": 33
        },
        {
            "dataset_id": "home/env/temperature",
            "value": 34
        },
        {
            "dataset_id": "home/env/temperature",
            "value": 35
        }
    ]
}
```

`count` が 5 になるのは、この dataset に他のデータを書き込んでいない場合です。Step E1 より前に同じ dataset へ書き込んでいると、その分だけ件数が増えます。

Step E1 で Seller が書いた 5 件を Buyer が読み出せました。これで Stage 6 は完了です。

---

## Step E5. audit log の連鎖

### 何を確認するか
- 1 つの dataset について、複数の主体と操作が順に記録されている

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=15" | python3 -m json.tool \
  | grep -E "raw_topic|reason|holder_did|subject_did|dataset_id"
```

下の表の 6 段階は、合わせて 10 行です。提示や読み出しをやり直した場合は、その分の行が先頭に増えるので、6 段階すべてが見えないときは `limit` を増やします。

期待される連鎖 (新しい順、抜粋):

| 段階 | raw_topic | reason | 主体 |
| --- | --- | --- | --- |
| 1. Buyer が読む | `platform/data` | `viewer_token_used:<jti>:1:views=event` | did:jwk:... (buyer) |
| 2. Buyer 提示 | `oid4vp/response` | `ok` | did:jwk:... (buyer) |
| 3. Buyer 受領 | `marketplace/issued` | `eth_did_bound:claim=...:eth=0x3C44...:tx=...` | did:jwk:... (buyer) |
| 4. bridge 連携 | `marketplace/claim` | `claim_received:<id>:tx=...` | eth:0x3C44... |
| 5. Seller 書き込み x5 | `platform/ingest` | `service_token_used:<jti>:1〜5` | did:jwk:... (seller) |
| 6. Seller 提示 | `oid4vp/response` | `ok` | did:jwk:... (seller) |

**注**: ハンズオン上は同じ wallet が seller / buyer を兼ねるので、
holder_did は同一になります。実運用では別端末・別 did:jwk になります。

### 観察ポイント

- (4) と (5) を結ぶのは **dataset_id**: 両方 `home/env/temperature`
- (4) が ETH 主体 → (3) で did:jwk と紐付き → (1) で did:jwk のまま読み出し、
  という流れで、eth アドレス → did:jwk の **2 つの身元**が、(3) で結び付く
- ServiceVC の `service_token_used` が 5 連続 → **`viewer_token_used:1` で 1 回読まれ、5 件がまとめて届く**

---

## 完了判定マトリクス

| 工程 | 確認項目 | 出力例 |
| --- | --- | --- |
| E0 | 環境起動 | `bridge: listening to 5 merchandise(s)` |
| E1 | ServiceVC 受領 | wallet に「IW3IP サービスクレデンシャル」(英語表示では「IW3IP Service Credential」) |
| E1 | ServiceToken 発行 | publisher ログ `service_token_issued jti=... token=... dataset=home/env/temperature ttl=3600s` |
| E1 | 5 件の連続 ingest | iter 1〜5 すべて `status: received` |
| E2 | Merchandise #3 が dataset_id を on-chain に持つ | 商品ページに `dataset_id: home/env/temperature`、bridge ログに `dataset=home/env/temperature` |
| E2 | bridge claim 発行 | `claim ok jti=...` |
| E3 | PurchaseViewerVC 受領 | wallet に「IW3IP 購入閲覧（Tier 1 / イベントのみ）」(英語表示では「IW3IP Purchase Viewer (Event-only)」) |
| E3 | eth_did_bound | audit `marketplace/issued` |
| E4 | merchandise から逆引きで 5 件取得 | `count: 5, rows: [..., {value: 31}, ..., {value: 35}]` |
| E5 | audit 連鎖が読める | `service_token_used` と `viewer_token_used` が同 dataset で連鎖 |

---

## v1 lane との対比 (再掲)

| 観点 | v1 (`emitUpload`) | v2 / Stage 6 |
| --- | --- | --- |
| seller の身元 | 暗黙 (Merchandise の owner) | ServiceVC の holder_did |
| seller の書き込み | (`mediator-owner` が simple-storage に置く) | publisher への ingest (audit 残る) |
| buyer の身元 | MetaMask の eth address のみ | eth + did:jwk (eth_did_bound で紐付け) |
| データ配信 | encryptURI 復号 | publisher API (Bearer ViewerToken) |
| 監査の網羅性 | on-chain Upload event のみ | publisher の audit log に 10 行 (Seller の提示 1 + 書き込み 5 + bridge の claim 1 + VC 発行 1 + Buyer の提示 1 + 読み出し 1) |

---

## トラブルシューティング

### A. bridge のログの `dataset=` が、商品のデータセットと合わない

**原因**: Merchandise が古いデプロイで `dataset_id` を持っていない (Stage 6 case B 以前のデプロイ)。このとき bridge は既定値の `home/env/temperature` を使います。温度の商品 (#0・#1・#3) ではログが同じに見えるので、見分けるときは #2 (`home/event/possible_littering`) か #4 (`home/event/flood_risk_high`) を買って、`dataset=` が `home/env/temperature` になっていないか確かめます。`/merchandise/<アドレス>` のページで `additionalInfo` を見ても確かめられます。

**対処**: Hardhat ノードを再起動 (`Ctrl+C` → `npx hardhat node --hostname 0.0.0.0`) してから
最新の `deployMerchandiseWithIoTMarket.ts` で再デプロイ。MetaMask は
chainId キャッシュのリセットが必要です ([Stage 5 のトラブルシューティング A](marketplace-vc-bridge.md#トラブルシューティング))。

### A2. Step E1 開始時に `SERVICE` が空になる

```
SERVICE=
```

**原因**: publisher を作り直した後で過去の `service_token_issued`
ログが消えている、または Step E1 の発行と提示がまだ終わっていない。
(Step E0 で publisher を作り直すので、それより前のセッションのトークンはログに残っていない)

**対処**: 「ServiceVC を **発行** → wallet で受領 → ServiceVC を
**提示**」の 2 ステップを実行してから token を grep する。発行と
提示は別 URL (`/issuer/offer` と `/verifier/request`) なので、両方を
実行すること。

### B. Step E4 で `count: 0`

**原因**: Step E1 の ServiceToken ingest が、提示と別 publisher セッションだった
(再起動した) 等で `app.state.ingested` がクリアされている。

**対処**: Step E1 と Step E4 の間で publisher を再起動しないこと。
再起動した場合は Step E1 からやり直してください。

### C. その他

[Stage 5 のトラブルシューティング](marketplace-vc-bridge.md#トラブルシューティング)
も参照してください。

---

## 限界

- **seller / buyer が同一 wallet**: seller と buyer を実際に分けるには、iPhone を 2 台
  使うか、wallet 内のアカウント切替に対応する UI が必要
- **SellerVC**: seller が `Merchandise` を登録するときに身元 VC を要求する
  仕組みは、本ページでは扱わない ([Stage 7](marketplace-seller-vc.md) で扱う)
- **連続性の観測**: ServiceToken の有効期間 (1 時間) のあいだに書き込みが続く中で、
  複数の buyer が読み出すケース (multi-tenant read) の負荷試験は未実施
- **EIP-712 署名**: eth_addr ↔ did:jwk のなりすまし対策は最小実装の段階

## 次に進む

次は [出品者の身元を裏付ける (Seller VC / Stage 7)](marketplace-seller-vc.md) です。出品者の身元を SellerVC で裏付けます。

- Hardhat ノード (ターミナル A) は、止めずに動かしたままにします。Stage 7 は、Step E0 でデプロイしたコントラクトを使います。起動し直した場合は、先に Step E0 をやり直します。
- publisher、bridge、iot-market-ui、Metro も動かしたままで構いません。publisher は、Stage 7 の Step S0 で、コードに変更があれば作り直されます (変更が無ければそのまま使います)。

## 関連

- [Marketplace VC Bridge — v1 / v2 設計仕様](../design/marketplace-vc-bridge-spec.md)
- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md)
- [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md)
- [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md)
- [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md)
