# 購入後に証明書をウォレットへ渡す (Bridge / Stage 5)

v2 の基本になるハンズオンです。マーケットプレイスでの購入をきっかけに買い手のスマホへ PurchaseViewerVC を発行し、提示によってデータを取得する流れを通します。

> **やること**: 購入 → bridge → PurchaseViewerVC → wallet → ViewerToken → 取得
>
> **前提**: [最短起動 (スタックを動かす)](../setup/quickstart.md) を一度通していること (`iot-market` と `iot-market-ui` の `npm install` を済ませるためです。最短起動のプロセスがまだ動いていれば、Step 1 ですべて止めます)。[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) と [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md) を通していること
>
> **起動しておくもの**: なし。このページで Hardhat ノード、publisher、bridge、iot-market-ui、Metro を順に起動します
>
> **使うもの**: PC + MetaMask + スマホ (iw3ip-wallet)
>
> **所要時間**: 約 60 分

!!! note "このページの位置付け"
    - Part 2 の 2.4 の 1 ページ目です ([ハンズオン](index.md#24-マーケットプレイス--ウォレット-v2-経路))。
    - 前のページ: [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md)
    - 次のページ: [ServiceVC で書いたデータを PurchaseViewerVC で読み出す (Stage 6)](marketplace-vc-end-to-end.md)

!!! abstract "v2 を試すハンズオン"
    マーケットプレイスでの購入を起点に、買い手のウォレットへ
    PurchaseViewerVC を発行し、提示によってデータを取得する
    一連の流れを試します。
    設計の詳細は [Marketplace VC Bridge — v1 / v2 設計仕様](../design/marketplace-vc-bridge-spec.md)
    を参照してください。

!!! tip "dataset の選択"
    この補足は任意です。初めてのときは読み飛ばして構いません。
    例は `home/env/temperature` で書かれていますが、Step 2 で実行する
    deploy script は Merchandise #2 (`home/event/possible_littering`) と
    Merchandise #4 (`home/event/flood_risk_high`) も登録します。
    PurchaseViewerVC の Presentation Definition
    ([purchase-viewer-possible-littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/purchase-viewer-possible-littering.json))
    があるのは、Stage 0 の 2 つのイベントのうち `possible_littering` だけなので、Stage 0 と同じイベントで
    購入動線を試すときは Merchandise #2 を使ってください。

## 目的

このハンズオンでは、**v1 (現行マーケット + MetaMask + 暗号化した URI による配信)**
に **v2 (VC 連携)** を追加したときに、認可がどう変わるかを確認します。

- 同じ人間が **2 つの身元** (ETH 鍵と did:jwk) を扱う意味
- ETH 支払いと VC 認可の **役割分離** (支払いと閲覧権限が別レイヤー)
- bridge service が on-chain Purchase event を off-chain VC 発行に
  つなぐ仕組み

## このページで分かること

- v1 (`emitUpload(encryptURI)` 復号) と v2 (`PurchaseViewerVC` 経由)
  が **同じ購入から並行して動く**こと
- `/marketplace/claim` が冪等 (同じ tx_hash を投げても 1 件しか発行されない)
- audit log に `eth_addr ↔ did:jwk` 紐付けが記録される
- `/platform/data?merchandise=<addr>` は ViewerToken が無いと呼べない

## 全体像

```mermaid
flowchart TB
  BUYER["buyer"]
  TX["Merchandise.purchase tx"]
  V1L["(任意) v1 lane: encryptURI 配信"]
  subgraph ALT["または"]
    direction LR
    BL["bridge listener"]
    UIP["iot-market-ui /purchased/[txHash]"]
  end
  PUB["publisher"]
  W1["iw3ip-wallet"]
  W2["iw3ip-wallet"]
  PD["/platform/data?merchandise=&lt;addr&gt;"]
  J["JSON データ取得"]
  BUYER -->|"iot-market-ui で商品を選び、MetaMask で purchase()"| TX
  TX -->|"Purchase event"| BL
  TX --> UIP
  TX -.-> V1L
  ALT -->|"POST /marketplace/claim (冪等 on tx_hash)"| PUB
  PUB -->|"pre_authorized_code を発行、deeplink を返す<br>audit: marketplace/claim"| W1
  W1 -->|"deeplink で OID4VCI 受領<br>→ PurchaseViewerVC (claims: merchandise/tx/eth)<br>audit: marketplace/issued (eth_did_bound)"| W2
  W2 -->|"OID4VP で提示<br>→ ViewerToken (60s 複数回可)"| PD
  PD -->|"ViewerToken Bearer で取得<br>audit: platform/data (viewer_token_used)"| J
```

次の図は、同じ流れを時間の順に並べたものです (bridge が申告する場合)。ブロックチェーン上 (on-chain) の処理は図の 1〜3 番目だけで、4 番目からはブロックチェーンの外 (off-chain) の VC のやり取りです。

```mermaid
sequenceDiagram
  autonumber
  participant B as 買い手の PC<br>(ブラウザ + MetaMask / curl)
  participant M as Merchandise コントラクト<br>(Hardhat、on-chain)
  participant BR as bridge
  participant P as publisher
  participant W as iw3ip-wallet<br>(iPhone)
  B->>M: purchase() (ページの Step 6)
  M->>M: Purchase event を記録
  BR->>M: Purchase event を polling で検知
  BR->>P: POST /marketplace/claim (merchandise_address、buyer_eth_addr、tx_hash、dataset_id)
  P-->>BR: claim_id、deeplink (bridge のログに出力)
  W->>P: deeplink で受け取る (OID4VCI、ページの Step 7)
  P-->>W: PurchaseViewerVC (eth_addr ↔ did:jwk を audit に記録)
  W->>P: PurchaseViewerVC を提示 (OID4VP、ページの Step 8)
  P->>P: 検証して ViewerToken (60 秒) を発行
  B->>P: GET /platform/data?merchandise=... (Bearer ViewerToken、ページの Step 9)
  P-->>B: データ (JSON)
```

ETH の支払いは図の 1 番目で終わり、閲覧の権限は 7 番目の VC と 9 番目の ViewerToken で決まります。bridge は 3〜4 番目で、ブロックチェーン上の購入を publisher に伝えるだけです。

## 必要な環境 { #前提 }

- [Stage 1](ha-ssi-wallet.md) と [Stage 3](ha-ssi-viewer.md) の動作確認が済んでいる
- iot-market-ui (Svelte) と Hardhat ローカルチェーンが起動できる
- iw3ip-wallet が iPhone 実機で動く (Metro bundler 接続済み)
- コマンド中の `$HOST_IP` と URL 中の `<HOST_IP>` は、PC の LAN IP を表します。使うターミナルごとに、最初に `export HOST_IP='<PC の LAN IP>'` を実行してください (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。ブラウザやスマホに入力する URL の `<HOST_IP>` は、同じ IP に置き換えます
- 教材リポジトリは `~/program/Blockchain_IoT_Marketplace`、ウォレットは `~/program/iw3ip-wallet` に clone した前提で、Mac と iPhone を使う手順を示します

---

## Step 1. Hardhat ノード起動

### 何を確認するか
- Hardhat ローカルチェーンが起動し、20 個のテストアカウントが利用可能になる
- buyer 用に Account #2 の秘密鍵をメモする (後で MetaMask に取り込む)

### 操作

[最短起動 (スタックを動かす)](../setup/quickstart.md) の Hardhat ノードと mediator (mediator-owner / mediator-buyer) が動いていれば、先にそれぞれ Ctrl+C で止めてください。古いノードが 8545 番を使ったままだと、次のコマンドが起動に失敗します。最短起動の IPFS も、`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down` で止めてください。IPFS と後で起動する publisher は、どちらもポート 8080 を使います。最短起動のフロントエンド (ターミナル 3、`npm run dev`) も Ctrl+C で止めてください。Step 6 で iot-market-ui を 5173 番で起動し直すためです。データ保管庫 simple-storage (ターミナル 4、ポート 3000) はこのページでは使わないので、Ctrl+C で止めて構いません。

ターミナル A (起動したまま):

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat node --hostname 0.0.0.0
```

### 期待出力 (一部抜粋)

```
Started HTTP and WebSocket JSON-RPC server at http://0.0.0.0:8545/

Accounts
========
Account #0: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 (10000 ETH)
Private Key: 0xac0974bec...

Account #2: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC (10000 ETH)
Private Key: 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a
...
```

**メモ**: Account #2 の秘密鍵 (`0x5de4...`)、Account #2 のアドレス (`0x3C44...`)。

---

## Step 2. コントラクトデプロイ

### 何を確認するか
- PubKey + IoTMarket + Merchandise×5 が一括デプロイされる
- IoTMarket と最初の Merchandise のアドレスをメモする (毎回固定値が出る)

### 操作

ターミナル B:

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat run scripts/deployMerchandiseWithIoTMarket.ts --network localhost
```

### 期待出力

```
Contract "PubKey" with 0x5FbDB2315678afecb367f032d93F642f64180aa3 deployed
Contract "IoTMarket" with 0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512 deployed
Contract "Merchandise" with 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0 deployed
Merchandise 0 registered
Contract "Merchandise" with 0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9 deployed
Merchandise 1 registered
Contract "Merchandise" with 0x0165878A594ca255338adfa4d48449f69242Eb8F deployed
Merchandise 2 registered
Contract "Merchandise" with 0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6 deployed
Merchandise 3 registered
Contract "Merchandise" with 0x610178dA211FEF7D417bC0e6FeD39F05609AD788 deployed
Merchandise 4 registered
```

**メモ**: IoTMarket = `0xe7f1725...` (これはハンズオン中で **何度も使う**)。
Merchandise アドレス 5 つ (購入時に 1 つずつ消費する)。

---

## Step 3. PubKey 登録 (buyer の事前準備)

### 何を確認するか
- `Merchandise.purchase()` 内部で `i_pubKey.getPubKey(tx.origin)` が呼ばれるため、
  購入する account (Account #2) は事前に **PubKey** コントラクトへの公開鍵登録が必要
- 登録漏れだと購入時に `PubKey__NotRegistered` で revert する

### 操作

ターミナル B (Hardhat console):

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat console --network localhost
```

console プロンプトで:

```javascript
const [marketOwner, iotOwner, buyer] = await ethers.getSigners();
const pubKey = await ethers.getContractAt(
  "PubKey",
  "0x5FbDB2315678afecb367f032d93F642f64180aa3",
  buyer
);
const tx = await pubKey.registerKey("[dummy-pubkey-for-handson]");
await tx.wait();
console.log("registered for:", await buyer.getAddress());
.exit
```

### 期待出力

```
registered for: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
```

**形式**: `[` で始まり `]` で終わる文字列なら何でも可 (`isPubKey()` が形式チェックのみ)。
本来は RSA 公開鍵 (v1 の経路で seller が暗号化に使う) ですが、このハンズオンでは v2 の経路だけを
確認するので dummy で十分です。

---

## Step 4. publisher + bridge を起動

### 何を確認するか
- publisher が PurchaseViewerVC を含む VC 種を発行できる状態
- bridge が Hardhat の Purchase event を購読し、Merchandise×5 を見ている

### 操作

ターミナル C で、最新のコードを取得します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
git checkout main && git pull --ff-only
```

bridge 用の env を書き、publisher と bridge を起動します。`$HOST_IP` は、`ipconfig getifaddr en0` で確認した LAN IP です。

```bash
cat > infra/.env <<EOF
BRIDGE_HARDHAT_RPC=http://host.docker.internal:8545
BRIDGE_IOT_MARKET_ADDRESS=0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
BRIDGE_PUBLIC_PUBLISHER_URL=http://$HOST_IP:8080
EOF

docker compose -f infra/docker-compose.yml \
  --profile ssi-wallet --profile mv-bridge \
  up --build -d
```

!!! warning "`cat > infra/.env` はファイルを上書きします"
    この手順は `infra/.env` を 3 行だけの内容に書き直します。Stage 7 を終えたあとにこの手順をやり直すと、あとから追記した行 (たとえば Stage 7 の `MARKETPLACE_HARDHAT_RPC`) が消えます。その場合は、消えた行を追記し直してください。

!!! note "Hardhat を起動し直して、この手順をやり直す場合"
    起動し直したチェーンで同じ購入をすると、取引の ID (tx hash) が前回と同じになります。publisher は購入の申告を取引の ID でメモリに覚えていて、同じ ID には前回の (使用済みの) コードを返すため、ウォレットが `/issuer/token` で 400 になります。やり直すときは publisher も作り直します (`docker compose -f infra/docker-compose.yml --profile mv-bridge up -d --force-recreate publisher bridge`)。発行用の鍵と監査ログはボリュームに保存されているので消えません。

### 期待出力 (確認 3 件)

#### 4-A. publisher ヘルスチェック

```bash
sleep 5
curl -s http://$HOST_IP:8080/health
```
→ `{"status":"ok","service":"publisher"}`

#### 4-B. PurchaseViewerVC が登録済か

```bash
curl -s http://$HOST_IP:8080/.well-known/openid-credential-issuer | python3 -m json.tool | grep -A1 PurchaseViewerVC
```
→ 出力の先頭部分は次のとおりです。

```text
        "PurchaseViewerVC": {
            "format": "dc+sd-jwt",
--
            "vct": "https://iw3ip.example/credentials/PurchaseViewerVC/v1",
            "scope": "PurchaseViewerVC",
            "display": [
--
        "PurchaseViewerVC.full": {
            "format": "dc+sd-jwt",
--
```

このあと、`PurchaseViewerVC.full` の `vct` の行と、`PurchaseViewerVC.access`・`PurchaseViewerVC.event` についても同じ形の行が続きます。

#### 4-C. bridge が Hardhat に接続して Merchandise を発見しているか

```bash
docker logs iw3ip-mv-bridge 2>&1 | tail -5
```
→
```
bridge: listening to 5 merchandise(s)
bridge: starting poll from block <現在のブロック番号>
bridge: started rpc=http://host.docker.internal:8545 market=0xe7f1725... publisher=http://publisher:8080
```

!!! warning "BRIDGE_PUBLIC_PUBLISHER_URL の設定は必須"
    これがないと、後の Step 6 で発行される deeplink 内の
    `credential_issuer` が既定値の `http://host.docker.internal:8080` になり、
    iPhone wallet が deeplink を開いたときにメタデータを取得できず、失敗します。

---

## Step 5. MetaMask 設定

### 何を確認するか
- MetaMask が Hardhat localhost (chain ID 31337) に接続できる
- buyer (Account #2) の秘密鍵がインポートされ 10000 ETH が見える

### 操作

ブラウザは **Chrome / Firefox / Brave 等の MetaMask 拡張対応**を使用 (Safari 不可)。

1. MetaMask 拡張アイコン → 上部のネットワーク名 → **「ネットワークを追加」**
2. 入力:
   - Network Name: `Hardhat localhost`
   - RPC URL: `http://<HOST_IP>:8545`
   - Chain ID: `31337`
   - Currency: `ETH`
3. 保存後、`Hardhat localhost` に切替
4. アカウントメニュー → **「秘密鍵をインポート」** → Step 1 でメモした Account #2 の秘密鍵

### 期待表示

- ネットワーク: `Hardhat localhost`
- アドレス: `0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC`
- 残高: `10000 ETH`

---

## Step 6. 購入 → bridge が Purchase event を捕捉

### 何を確認するか
- MetaMask 経由で `Merchandise.purchase()` が成功する
- bridge が **Purchase event を polling で検知**して `/marketplace/claim` を呼び出す
- publisher の audit log に `marketplace/claim` 行が新規で残る

### 操作 A: ブラウザ経由 (通常の手順)

iot-market-ui を起動 (ターミナル D):

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market-ui
cat > .env.local <<EOF
VITE_RPC_URL=http://$HOST_IP:8545
VITE_PUBLISHER_URL=http://$HOST_IP:8080
EOF
npm run dev -- --host 0.0.0.0 --port 5173
```

PC ブラウザ (Chrome 等) で次にアクセス:
```
http://<HOST_IP>:5173/merchandise/0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9
```

(Merchandise #1 の例です。一度購入した Merchandise は state が IN_PROGRESS になり、再度は購入できません。やり直すときは、未購入の Merchandise のアドレスを使ってください)

「Purchase!」→ MetaMask で確認 → tx 送信。確定後、自動で
`/purchased/<txHash>?merchandise=...&dataset=...&buyer=...` に遷移し、QR と deeplink が表示されます。

### 操作 B: MetaMask が動かない場合の代替手順

この手順は、操作 A で購入できなかった場合だけ行います。操作 A で購入できた場合は飛ばして、期待出力の確認に進みます。

ターミナル B (Hardhat console):

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market
npx hardhat console --network localhost
```

```javascript
const [marketOwner, iotOwner, buyer] = await ethers.getSigners();
const merch = await ethers.getContractAt(
  "Merchandise",
  "0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9",
  buyer
);
const tx = await merch.purchase({ value: await merch.getPrice() });
const r = await tx.wait();
console.log("tx hash:", r.hash, "status:", r.status);
.exit   // コンソールを抜けてシェルに戻る
```

→ `tx hash: 0x4e7c...` `status: 1`

### 期待出力 (5 秒待ってから確認)

#### 6-A. bridge ログで Purchase event を捕捉

```bash
docker logs iw3ip-mv-bridge 2>&1 | tail -5
```
→
```
bridge: Purchase event from 0xDc64a140... buyer=0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC dataset=home/env/temperature tx=0x4e7c3e0a...
bridge: claim ok jti=2b417b32e6566830 deeplink=openid-credential-offer://?credential_offer=...
```

この `jti=` の値は claim_id です (bridge のログでは `jti` と表示されます)。Step 7-B と Step 10 で監査ログの `claim=` と見比べるので、メモしておきます。

#### 6-B. audit log に marketplace/claim 行

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=2" | python3 -m json.tool
```
結果は新しい順のリストです。先頭の行が `marketplace/claim` になります (残りの行は `...` で省略しています):

```json
[
    {
        "id": ...,
        "ts": "...",
        "action": "allow",
        "subject_did": "eth:0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC",
        "dataset_id": "home/env/temperature",
        "purpose": "purchase",
        "reason": "claim_received:2b417b32e6566830:tx=0x4e7c3e0a...",
        "message_hash": "",
        "raw_topic": "marketplace/claim",
        "holder_did": null,
        "vc_hash": null,
        "presentation_verified": "allow"
    },
    ...
]
```

ここまでで、on-chain の購入が publisher に伝わり、VC を発行する準備ができました。

---

## Step 7. iPhone wallet で PurchaseViewerVC を受領

### 何を確認するか
- bridge の deeplink を iPhone wallet (iw3ip-wallet) で開いて VC 発行を受ける
- VC の claims に `merchandise_address` / `tx_hash` / `buyer_eth_addr` が乗っている
- publisher が **eth_addr ↔ did:jwk の紐付けを audit log に記録する**

### 事前準備: Metro bundler 起動

iPhone の wallet が `No script URL provided` エラーで開けない場合は、Metro が起動していません。
ターミナル E:

```bash
cd ~/program/iw3ip-wallet
npx react-native start
```

`Metro waiting on...` を確認。wallet で「Reload JS」を押せば通常の画面に戻ります。

### 操作: deeplink を QR で iPhone に渡す

```bash
DEEPLINK=$(docker logs iw3ip-mv-bridge 2>&1 | grep "claim ok" | tail -1 | sed -E 's/.*deeplink=//')
echo "$DEEPLINK"
```

deeplink を QR コードにして、Mac のブラウザで開きます。

```bash
ENCODED=$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" "$DEEPLINK")
open "https://api.qrserver.com/v1/create-qr-code/?size=400x400&data=$ENCODED"
```

`open` は macOS のコマンドです。Linux では `xdg-open`、Windows (WSL) では `explorer.exe` に読み替えるか、表示された URL をブラウザに貼り付けてください。

iPhone のカメラで QR を読み取ると wallet が起動し、「IW3IP 購入閲覧（Tier 1 / イベントのみ）」の承認画面 (英語表示では「IW3IP Purchase Viewer (Event-only)」) が出るので承認します。

!!! warning "QR 生成に外部サービスを使います"
    上のコマンドは deeplink の内容を外部の QR 生成サービス (api.qrserver.com) に送ります。deeplink には VC 発行用のコードが含まれるため、ローカルのハンズオン環境以外では使わないでください。

!!! note "購入から 30 分以内に受け取る"
    deeplink に含まれる VC 発行用のコード (pre-authorized code) の有効期限は、bridge が購入を申告してから 30 分です。Step 6 の購入から 30 分以内に wallet で受け取ってください。期限を過ぎると、wallet の受け取りが失敗し、publisher の `/issuer/token` が `400 invalid_grant` を返します。publisher は購入の申告を取引ハッシュ (tx_hash) ごとに 1 回だけ記録するので、同じ購入からは同じ (期限切れの) コードしか得られません。期限が切れたら [トラブルシューティング](#トラブルシューティング) の F を参照してください。


### 期待結果

#### 7-A. wallet の VC 一覧で claims を展開すると次が見える

- `dataset_id`: `home/env/temperature`
- `merchandise_address`: `0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9`
- `buyer_eth_addr`: `0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC`
- `tx_hash`: `0x4e7c3e0a...`
- `allowed_actions`: `["read"]`

#### 7-B. audit log で eth↔did 紐付けが記録される

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=3" | python3 -m json.tool
```
結果は新しい順のリストです。先頭の行が `marketplace/issued` になります (残りの行は `...` で省略しています):

```json
[
    {
        "id": ...,
        "ts": "...",
        "action": "allow",
        "subject_did": "did:jwk:eyJhbG...",
        "dataset_id": "home/env/temperature",
        "purpose": "purchase_link",
        "reason": "eth_did_bound:claim=2b417b32...:eth=0x3C44...:tx=0x4e7c3e0a...",
        "message_hash": "",
        "raw_topic": "marketplace/issued",
        "holder_did": "did:jwk:eyJhbG...",
        "vc_hash": null,
        "presentation_verified": "allow"
    },
    ...
]
```

**この `eth_did_bound` 行を確認できれば、Stage 5 の主要な確認は完了です**。
MetaMask の鍵と wallet の鍵が「同じ人物」として publisher 上で結びつきました。

---

## Step 8. ViewerToken を取り出す

### 何を確認するか
- wallet で **PurchaseViewerVC を提示**すると ViewerToken (60 秒間、何度でも使える) が払い出される
- ConsentVC (Stage 1) や ViewerVC (Stage 3) と区別して、購入連動の VC を選ぶ

### 操作

PC ブラウザで:
```
http://<HOST_IP>:8080/verifier/request?dataset_id=home/env/temperature&vc_kind=PurchaseViewerVC
```

`vc_kind=PurchaseViewerVC` は必須です (指定しないと ConsentVC 用の Presentation Definition が選ばれます)。

QR または deeplink から iPhone wallet を開き、**PurchaseViewerVC を選択して提示**します。

publisher のログから token を取り出します。

```bash
PUB=$(docker ps -qf name=publisher)
TOKEN=$(docker logs $PUB 2>&1 \
  | grep "viewer_token_issued vc_kind=PurchaseViewerVC" | tail -1 \
  | sed -E 's/.*token=([^ ]+).*/\1/')
echo "TOKEN=$TOKEN"
```

### 期待出力

```
TOKEN=oJVsNtb5Un1NginSyyCcJavThu9WkTxRT6b8uhmWjRc
```

(publisher のログは 1 行が JSON で、その `"message"` に次の内容が入ります: `viewer_token_issued vc_kind=PurchaseViewerVC jti=cc38f06e... token=... dataset=home/env/temperature ttl=60s views=event`)

---

## Step 9. データ取得 (`merchandise=<addr>` 逆引き)

### 何を確認するか
- ViewerToken で `/platform/data` を呼び出せる
- `merchandise=<contract address>` を query に渡すと、publisher が **dataset_id を逆引き**して同じ結果を返す
- 期限切れ (60 秒経過) で 401 になる

### 操作 (60 秒以内)

```bash
MERCHANDISE=0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9

curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST_IP:8080/platform/data?merchandise=$MERCHANDISE" | python3 -m json.tool
```

### 期待出力

```json
{
    "dataset_id": "home/env/temperature",
    "count": 0,
    "read_count": 1,
    "seller_did": "unknown",
    "allowed_views": [
        "event"
    ],
    "rows": []
}
```

`count: 0` でも認可は通っているので問題ありません。実データは別途 `POST /platform/ingest`
(Stage 1) で投入できますが、本ハンズオンの目的は認可ロジックの確認です。

`count` が 0 になるのは、この dataset にまだ何も書き込んでいない場合です。publisher は書き込まれたデータをメモリに保持するので、前のハンズオンで同じ dataset に書き込み、その後 publisher を作り直していなければ、その分の件数と `rows` が返ります。これも正常です。

### 期限切れの確認 (60 秒経過後)

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST_IP:8080/platform/data?dataset_id=home/env/temperature" | python3 -m json.tool
```
→
```json
{
    "detail": "viewer_token_expired"
}
```

これも Stage 5 / Stage 3 仕様通りの正常動作です。

---

## Step 10. 監査ログの全体像

### 何を確認するか
- 1 購入から **少なくとも 4 行**の audit log が連鎖して残る
- on-chain (ETH 鍵) と off-chain (did:jwk) の対応関係が読み取れる

### 操作

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=10" | python3 -m json.tool
```

### 期待出力 (新しい順)

| id | raw_topic | reason | subject |
| --- | --- | --- | --- |
| (最新) | `platform/data` (action=`deny`) | `viewer_token_expired` | `unknown` |
| -1 | `platform/data` | `viewer_token_used:cc38f06e...:1:views=event` | `did:jwk:...` |
| -2 | `oid4vp/response` | `ok` | `did:jwk:...` |
| -3 | `marketplace/issued` | **`eth_did_bound:claim=2b417b32...:eth=0x3C44...:tx=0x4e7c...`** | `did:jwk:...` |
| -4 | `marketplace/claim` | `claim_received:2b417b32...:tx=0x4e7c...` | `eth:0x3C44...` |

最新の行は、Step 9 の期限切れ確認で拒否されたときの記録です。期限切れの確認をしていなければ、この行はありません。

`marketplace/claim` (eth_addr 主体) と `marketplace/issued` (did:jwk 主体) が **同じ claim_id でリンク**していることを確認してください。これが、支払いをした ETH アドレスと VC を提示した DID を結び付ける記録です。

---

## v1 lane との対比

同じ購入で、v1 の経路 (encryptURI 配信。以下 v1 lane) も並行して動いています。
seller 側で `Merchandise.emitUpload(encryptURI)` を呼んでいれば、
buyer の MetaMask 側でも従来通りの暗号化 URI が見えます。

| 観点 | v1 (`emitUpload`) | v2 (`PurchaseViewerVC`) |
| --- | --- | --- |
| 配信形態 | encryptURI (公開鍵暗号) | publisher API (Bearer) |
| 鍵の管理 | MetaMask の ETH 鍵 | wallet の did:jwk |
| データ取得元 | simple-storage (`mediator-owner` 経由。IPFS にはメタデータだけ) | publisher の `/platform/data` |
| 監査ログ | on-chain Upload event のみ | publisher audit log (eth_did_bound 込み) |
| 撤回 | 鍵の漏洩で再暗号化 | wallet で VC 破棄 |

---

## 完了判定マトリクス

下表の項目をすべて確認できれば Stage 5 は完了です。

| 工程 | 確認項目 | 出力例 / 場所 |
| --- | --- | --- |
| Step 1 | Hardhat ノード起動 | `Started HTTP and WebSocket JSON-RPC server at http://0.0.0.0:8545/` |
| Step 2 | コントラクトデプロイ | `Contract "IoTMarket" with 0xe7f1725...` |
| Step 3 | PubKey 登録 | `registered for: 0x3C44...` |
| Step 4-A | publisher 起動 | `{"status":"ok","service":"publisher"}` |
| Step 4-B | PurchaseViewerVC が露出 | issuer metadata に `"vct": ".../PurchaseViewerVC/v1"` |
| Step 4-C | bridge が Hardhat に接続 | `bridge: listening to 5 merchandise(s)` |
| Step 5 | MetaMask 残高 | `10000 ETH` (Account #2) |
| Step 6-A | bridge が Purchase 検知 | `bridge: claim ok jti=...` |
| Step 6-B | audit に marketplace/claim | `subject=eth:0x3C44...`, `reason=claim_received:...` |
| Step 7-A | wallet で VC 受領 | claims に `merchandise_address` / `tx_hash` / `buyer_eth_addr` |
| Step 7-B | audit に eth_did_bound | `raw_topic=marketplace/issued`, `holder_did=did:jwk:...` |
| Step 8 | ViewerToken 発行 | publisher ログ `viewer_token_issued vc_kind=PurchaseViewerVC` |
| Step 9 | merchandise 逆引き取得 | `{"dataset_id": "home/env/temperature", "read_count": 1}` |
| Step 9 (続) | 60 秒後 401 | `{"detail": "viewer_token_expired"}` |
| Step 10 | audit log 4 行連鎖 | `marketplace/claim` → `marketplace/issued` → `oid4vp/response` → `platform/data` |

---

## トラブルシューティング

実機検証で発生した問題とその対処です。

### A. MetaMask が `chainId エラー` で tx を送れない

```
MetaMask - RPC Error: Trying to send a raw transaction with an invalid chainId.
```

**原因**: Hardhat ノードを再起動した後、MetaMask 側に古い nonce / chainId キャッシュが残っている。

**対処**: MetaMask → Settings → Advanced → **「Clear activity tab data」** または **「Reset Account」**。
それでも解決しない場合は **Step 6 操作 B (Hardhat console)** で購入を代替実行できます。bridge と publisher の動作確認には十分です。

### B. Purchase が `0x295f0a57` で revert

```
Error: VM Exception while processing transaction: reverted with an unrecognized custom error
```

**原因**: `PubKey__NotRegistered`。Step 3 をスキップした、または Account #2 以外で PubKey を登録した。

**対処**: Step 3 を再実行。Hardhat console で `pubKey.registerKey("[...]")` を **buyer (Account #2)** で呼ぶ。

### C. iPhone wallet が deeplink を開いた瞬間に落ちる / 何も表示されない

**原因 1**: bridge から発行された deeplink 内の `credential_issuer` が
既定値の `http://host.docker.internal:8080` になっており、iPhone から到達不能。

**対処**: `infra/.env` に `BRIDGE_PUBLIC_PUBLISHER_URL=http://<HOST_IP>:8080` を設定して
bridge を再起動 (Step 4)。作り直した bridge は起動後の購入しか検知せず、すでに申告した購入の deeplink も変わらないので、まだ買っていない温度の Merchandise (#0 `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` ないしは #3 `0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6`) を Step 6 の手順で購入してから (Step 7 以降も温度のデータセットを前提にしているため。Step 9 の `MERCHANDISE` もそのアドレスに置き換える)、新しい deeplink の `credential_issuer` が
LAN IP になっていることを確認:

```bash
DEEPLINK=$(docker logs iw3ip-mv-bridge 2>&1 | grep "claim ok" | tail -1 | sed -E 's/.*deeplink=//')
echo "$DEEPLINK" | python3 -c "import sys,urllib.parse,json; d=urllib.parse.unquote(sys.stdin.read().split('credential_offer=',1)[1]); print(json.loads(d)['credential_issuer'])"
```

期待する出力:

```text
http://<HOST_IP>:8080
```

`http://host.docker.internal:8080` ではなく、PC の LAN IP が表示されれば正しく設定できています。

**原因 2**: wallet が `No script URL provided` エラー画面を出している = Metro bundler 未起動。

**対処**: `cd ~/program/iw3ip-wallet && npx react-native start` を別ターミナルで起動し、
wallet の「Reload JS」を押す。

**原因 3**: wallet 側で issuer metadata が古いキャッシュのまま。

**対処**: iPhone のアプリスイッチャーで wallet を **完全終了** → 再起動。

### D. bridge ログに `Purchase event` が一度も出ない

```
bridge: listening to 5 merchandise(s)
@TODO TypeError: results is not iterable
```

**原因**: 古いコード (filter 購読) が残っている。最新コードでは `getLogs` polling に変更済み。

**対処**:
```bash
cd ~/program/Blockchain_IoT_Marketplace
git checkout main && git pull --ff-only
docker compose -f infra/docker-compose.yml --profile mv-bridge up --build -d bridge
```

### E. iPhone から `<HOST_IP>:8080/health` に届かない

**原因**: PC とスマホが別ネットワークか、Mac の LAN IP が変わっている。

**対処**:
```bash
ipconfig getifaddr en0
```
変わっていれば、新しい IP に合わせて次をすべて直す。

- 各ターミナルの `export HOST_IP='<新しい IP>'`
- `iot-market-ui/.env.local` の `VITE_RPC_URL` と `VITE_PUBLISHER_URL`。直したら `npm run dev` を起動し直す
- MetaMask に追加したネットワークの RPC URL (PC のブラウザの MetaMask 拡張。Stage A を行った場合はスマホの MetaMask Mobile も)
- `infra/.env` の `BRIDGE_PUBLIC_PUBLISHER_URL`。直したら bridge を作り直す (`docker restart` では `.env` を読み直さない)

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile mv-bridge up -d --force-recreate bridge
```

### F. wallet が VC を受け取れず、publisher の `/issuer/token` が `400 invalid_grant` を返す

```bash
docker logs $(docker ps -qf name=publisher) 2>&1 | grep "/issuer/token" | tail -2
```

```text
{"ts": "2026-...", "level": "ERROR", "logger": "ssi.error", "message": "HTTP 400 on POST /issuer/token: invalid_grant"}
INFO:     172.18.0.1:54321 - "POST /issuer/token HTTP/1.1" 400 Bad Request
```

1 行目は publisher のエラーログで、1 行の JSON です (`logger` が `ssi.error`、`message` が `HTTP 400 on POST /issuer/token: invalid_grant`)。2 行目は uvicorn のアクセスログで、JSON ではない普通の行です。`ts` の値、IP アドレス、ポート番号は環境ごとに変わります。

**原因**: deeplink に含まれるコード (pre-authorized code) の有効期限 (購入の申告から 30 分) が切れている、または同じコードですでに一度受け取っている。publisher の `/marketplace/claim` は取引ハッシュ (tx_hash) ごとに冪等で、同じ購入を申告し直しても同じコードを返します。そのため、deeplink を取り出し直したり bridge を作り直したりしても解決しません。

**対処**: まだ買っていない温度の Merchandise (#0 `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` ないしは #3 `0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6`) を Step 6 の手順で購入し、Step 7 の手順で 30 分以内に wallet で受け取る。Step 9 の `MERCHANDISE` もそのアドレスに置き換える。

---

## このハンズオンの限界 (将来課題)

- **eth_addr ↔ did:jwk のなりすまし対策**: 現在の最小実装は bridge / フロント
  からの POST を信用するだけです。本番では EIP-712 署名で「この tx は
  私のもの」と holder に証明させる必要がある (詳細は [Marketplace VC Bridge — v1 / v2 設計仕様](../design/marketplace-vc-bridge-spec.md) の [§7.2](../design/marketplace-vc-bridge-spec.md#72-本番想定-将来-eip-712-署名検証))
- **dataset_id の発見**: iot-market-ui と bridge は、Merchandise の `additionalInfo` から `dataset_id` を読む
  (見つからないときは `home/env/temperature`)。商品ごとにデータセットが違うことは [Stage 6](marketplace-vc-end-to-end.md) で確かめる
- **ServiceVC との統合**: 連続する MQTT の書き込みを VC で認可する仕組み (Stage 4 prep) と、
  購入に連動して読み出す仕組み (Stage 5) は独立している。両方を組み合わせるシナリオは
  [Stage 6](marketplace-vc-end-to-end.md) で扱う

## 次に進む

次は [ServiceVC で書いたデータを PurchaseViewerVC で読み出す (Stage 6)](marketplace-vc-end-to-end.md) です。同じ環境で、ServiceVC での書き込みから PurchaseViewerVC での読み出しまでを通します。

- Hardhat ノード (ターミナル A) は、次のページの Step E0 で止めて起動し直します。
- publisher と bridge は動かしたままで構いません。Step E0 で作り直します。
- iot-market-ui (ターミナル D) と Metro (ターミナル E) は、動かしたままにします。

## 関連

- [Marketplace VC Bridge — v1 / v2 設計仕様](../design/marketplace-vc-bridge-spec.md) — 全体構造
- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) — 書き込み単回認可
- [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md) — 複数回の読み出しを認可 (v1、dataset を直接指定)
- [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) — M2M 連続書き込み
