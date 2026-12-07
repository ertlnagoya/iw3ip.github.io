# スマホでマーケットを開いて購入する (v1)

v1 マーケットプレイス (MetaMask [1] で購入し、データは simple-storage (:3000) 経由で受け渡す) を、スマホのブラウザで開いて購入するところまで確かめます。VC 連携 (v2) のスマホの動線は、別ページの [スマホアプリで購入から閲覧まで (Stage A)](marketplace-mobile-app.md) で扱います。

> **やること**: スマホのブラウザでマーケットプレイス画面を開き、購入操作まで確かめる
>
> **前提**: [ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3 (PC での出品と購入) を済ませていること。[最短起動 (スタックを動かす)](../setup/quickstart.md) で v1 スタックが立ち上がっていること
>
> **起動しておくもの**: 1.3 で使った最短起動のスタック (ターミナル 1〜7。IPFS と PostgreSQL を含む)。publisher は使いません
>
> **使うもの**: PC + スマホ (同じネットワーク)
>
> **所要時間**: 約 20 分

!!! note "このページの位置付け"
    - Part 1 の 1.4 です ([ハンズオン](index.md#14-スマホでマーケットを開いて購入する))。このページは任意です。Part 1 の成功判定には含みません。
    - 先に、PC での出品と購入 ([ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3) を済ませます。このページは、その画面をスマホで開きます。
    - 1.3 のあとに IPFS を止めた場合は、[最短起動 (スタックを動かす)](../setup/quickstart.md) の手順 5 で起動し直します。
    - 前のページ: [ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路) の 1.3
    - 次のページ: Part 2 の 2.1 ([検知イベントだけを共有する](webcam-event-sharing.md) または [防災イベントを共有する](environment-disaster.md))

## 目的

スマホからマーケットを開き、商品を購入できることを確かめます。

## このページで分かること

- スマホからマーケット画面に接続するために何が必要か
- iot-market-ui が公開するルート (`/`, `/merchandise/[address]`,
  `/purchased/[txHash]`, `/seller` 等) の役割
- 開いたとき・購入したときに見るべき画面

!!! info "`/mobile` は実装されていません"
    過去の演習用プログラム (`examples/hands_on/mobile_viewer/`) は
    架空の `/mobile` ルートを前提にしていますが、現在の `iot-market-ui`
    にこのルートはありません。実際に開く URL は「最短ルート」で示します。

## つまずきやすい点

- PC 側を `0.0.0.0` で公開していないとスマホから届かない
- 同じ Wi-Fi に見えてもネットワークが分かれていると接続できない
- 購入操作は MetaMask モバイルのブラウザ経由でないと進みにくい

## 必要な環境

- `iot-market-ui` が起動できる
- PC とスマホが同じ LAN / Wi-Fi に接続されている
- スマホで MetaMask モバイルアプリ、または同等のウォレットブラウザが使える

## 演習用プログラム

この節は任意です。演習用プログラムは `/mobile` ルートを前提にしていますが、今の `iot-market-ui` にこのルートはありません。この節を飛ばしても、下の「最短ルート」以降の手順だけで 1.4 は完了します。

- [問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/mobile_viewer/problem_program.py)
- [解答用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/mobile_viewer/answer_program.py)
- [演習説明](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/mobile_viewer/README.md)

この演習では、PC の LAN IP からスマホ用 URL を組み立てます。
問題用プログラムは架空の `/mobile` 前提なので、現在の UI で動かす場合は
homepage `/` をスマホで開く形に読み替えてください。

## 最短ルート

最初は次の 5 手順で十分です。

1. `iot-market-ui/.env.local` を用意し、接続先を自分の環境に合わせる (PC のみなら `127.0.0.1`、スマホからなら LAN IP)
2. `iot-market-ui` を `0.0.0.0:5173` で起動する
3. PC の LAN IP を確認する
4. スマホで `http://<HOST_IP>:5173/` を開く (homepage)
5. 検索 UI が見えることを確認する

その後の分岐:

- **個別の商品を見る場合**: `http://<HOST_IP>:5173/merchandise/<address>` を直接開く
  (アドレスは `mediator-owner` のターミナルに表示された `Product deployed: 0x…` のアドレス ([ハンズオン](index.md) 1.3 の出品手順で、USB ウェブカメラサンプルを mock モードで動かして作る。最短起動の手順 2 でデプロイした 5 件は、購入してもデータが届きません))
- **購入まで確認したい場合**: MetaMask モバイルのブラウザで開きます
- **VC 連携 (v2) を試したい場合**: [スマホアプリで購入から閲覧まで (Stage A)](marketplace-mobile-app.md)
  に進みます
- 接続で止まる場合: 先に [トラブル時](#トラブル時) を確認してください

## 接続の前提を整える

次の図は、スマホから PC へのつながり方です。スマホからは、PC の LAN IP の 2 つのポート (5173 と 8545) に届く必要があります。

```mermaid
flowchart LR
  subgraph PHONE["スマホ"]
    BR["MetaMask のブラウザ"]
    MM["MetaMask のウォレット<br>(Account #35;2)"]
  end
  subgraph PC["PC (LAN IP)"]
    UI["iot-market-ui<br>0.0.0.0:5173 で待ち受け"]
    HH["Hardhat ノード<br>0.0.0.0:8545 で待ち受け"]
  end
  BR -->|"#lt;HOST_IP#gt;:5173 を開く"| UI
  BR -->|"商品情報を読む<br>(.env.local の VITE_RPC_URL)"| HH
  MM -->|"購入の取引<br>(MetaMask に追加した RPC URL)"| HH
```

`.env.local` や MetaMask の接続先が `127.0.0.1` のままだと、スマホは自分自身を指してしまい、PC に届きません。

### 0. フロントの接続先を設定 (.env.local) { #env-local }

`iot-market-ui` は、ブロックチェーン (RPC) と publisher の接続先を `iot-market-ui/.env.local` から読み込みます。接続先が間違っていると、商品ページが **HTTP 500** になります (ファイルが無い場合は RPC に `127.0.0.1`、publisher に `localhost` が使われるため、スマホからは接続できません)。まず雛形をコピーして自分の環境に合わせます。

```bash
cd ~/program/Blockchain_IoT_Marketplace/iot-market-ui
cp .env.example .env.local
```

`.env.local` を編集し、利用シーンに合わせて host を設定します。

- **PC だけで確認する場合**: `127.0.0.1` のままで構いません。

    ```
    VITE_RPC_URL=http://127.0.0.1:8545
    VITE_PUBLISHER_URL=http://127.0.0.1:8080
    ```

- **スマホから操作する場合**: PC の LAN IP に置き換えます。IP は `ipconfig getifaddr en0` (macOS) で調べます (手順 2 と同じコマンド)。

    ```
    VITE_RPC_URL=http://<HOST_IP>:8545
    VITE_PUBLISHER_URL=http://<HOST_IP>:8080
    ```

!!! warning "スマホから使うときは Hardhat ノードも LAN 公開する"
    既定の `npx hardhat node` は `127.0.0.1` だけで待ち受けるため、スマホや
    MetaMask モバイルから届きません。スマホで操作する場合は、ノードを
    `npx hardhat node --hostname 0.0.0.0` で起動し直し、PC のファイアウォールで
    `8545` を許可してください。

    ノードを起動し直すとチェーンが空に戻り、デプロイしたコントラクトは消えます。
    起動し直したら [最短起動 (スタックを動かす)](../setup/quickstart.md) の手順 2 (デプロイ) をやり直し、
    `mediator-owner` と `mediator-buyer` も再起動してください。デプロイの結果は毎回同じになるため、以前と同じ商品アドレスがまた表示されることがありますが、中身は新しくデプロイした別の商品です。以前のアドレスをブックマークなどで開いても、以前の商品にはつながりません。
    USB ウェブカメラ (または HUSKYLENS2) の mock をもう一度動かし、新しく表示された `Product deployed` のアドレスを使います。

`.env.local` を変更したら、フロント (`npm run dev` で起動する Vite の開発サーバー [2]) を再起動して反映します。

### 1. PC側をLAN公開で起動

先に、[最短起動 (スタックを動かす)](../setup/quickstart.md) のターミナル 3 で動いている `npm run dev` を Ctrl+C で止めます (同じポート 5173 を使うため。止めないと新しいサーバーが別のポートで起動します)。そのあと、手順 0 で `iot-market-ui` に移動したターミナルで実行します。

```bash
npm run dev -- --host 0.0.0.0 --port 5173
```

### 2. PCのLAN IPを確認

手順 1 のターミナルは `npm run dev` が動いたままなので、別のターミナルで実行します。

```bash
ipconfig getifaddr en0
```

`ipconfig getifaddr en0` は macOS のコマンドです。Windows では `ipconfig`、Linux では `ip addr` で確認します。以下の手順に出てくる `<HOST_IP>` は、ここで得られた IP アドレスに置き換えてください (OS 別の調べ方は [ハンズオン](index.md#host-ip) にもまとめています)。

## スマホでマーケットを開く

### 3. スマホでアクセス

```txt
http://<HOST_IP>:5173/
```

例 (homepage):

```txt
http://192.168.1.20:5173/
```

個別の商品を直接開く場合 (アドレスは `mediator-owner` のターミナルに表示された `Product deployed: 0x…` のアドレス ([ハンズオン](index.md) 1.3 の出品手順で、USB ウェブカメラサンプルを mock モードで動かして作る。最短起動の手順 2 でデプロイした 5 件は、購入してもデータが届きません。1.3 ですでに買った商品は、もう一度は買えません)):

```txt
http://<HOST_IP>:5173/merchandise/<merchandise_address>
```

### 4. 購入時の注意

- スマホで購入する場合は MetaMaskモバイル内ブラウザを推奨
- MetaMask モバイルにローカルチェーンのネットワークを追加しておく:
    - RPC URL: `http://<HOST_IP>:8545` (例: `http://192.168.1.20:8545`)
    - チェーン ID: `31337` / 通貨記号: `ETH`
- MetaMask モバイルにも **Account #2 の Private Key** をインポートし、そのアカウントで購入する ([最短起動 (スタックを動かす)](../setup/quickstart.md#metamask-のローカルチェーン設定) と同じ鍵)。公開鍵が登録されているのは、仲介プロセスが使う Account #1 (`mediator-owner`) と Account #2 (`mediator-buyer`) だけです。購入者側の仲介プロセスは Account #2 として動きます。Account #1 で買うとデータは `mediator-owner` の `downloads` に届き、それ以外のアカウントでは取引が失敗 (revert) します
- ネットワーク追加が拒否される場合は、ノードを `--hostname 0.0.0.0` で起動しているか、`.env.local` と MetaMask の RPC が **127.0.0.1 ではなく PC の LAN IP** になっているかを確認

### 5. 確認ポイント

次の図は、購入してからデータが `mediator-buyer` に届くまでの流れ (v1 経路) です。

```mermaid
sequenceDiagram
  autonumber
  participant S as スマホ<br>(MetaMask のブラウザ)
  participant M as 商品のコントラクト<br>(Merchandise、Hardhat :8545)
  participant O as mediator-owner<br>(Account #35;1)
  participant ST as simple-storage<br>(:3000)
  participant B as mediator-buyer<br>(Account #35;2)
  Note over M,B: 起動時に、Account #35;2 の公開鍵を<br>PubKey コントラクトに登録済み
  S->>M: purchase() (Account #35;2 で署名した取引)
  M-->>O: Purchase イベント (購入者の公開鍵)
  M-->>B: Purchase イベント (You bought a product of ...)
  O->>ST: イベントファイルを上げる
  ST-->>O: 保存先 (URI)
  O->>M: emitUpload (公開鍵で暗号化した URI)
  M-->>B: Upload イベント (暗号化した URI)
  B->>B: 自分の秘密鍵で URI を復号する
  B->>ST: ファイルをダウンロードする (File downloaded successfully)
  B->>M: verify (ファイルのハッシュ)
  M-->>B: 結果 (Verification result: true)
```

データそのものはチェーンに書きません。チェーンに書くのは、購入者の公開鍵で暗号化した保存先です。復号できるのは対応する秘密鍵を持つ `mediator-buyer` だけなので、手順 4 では Account #2 で購入します。最後に、届いたファイルのハッシュを商品のコントラクトと照合します。

- iot-market-ui の検索 UI または商品ページがスマホで開ける
- 個別 Merchandise ページで購入操作が走る
- 購入後は `/purchased/[txHash]` に移ります。この画面は publisher の `/marketplace/claim` を呼んで VC 受け取り用の QR を出す v2 用の画面です。v1 では publisher を起動していません。`VITE_PUBLISHER_URL` の `:8080` で応答するのは、[最短起動](../setup/quickstart.md) の手順 5 で起動した IPFS のゲートウェイで、`/marketplace/claim` を持たないため、「エラー: ...」と表示されます。これは想定どおりの表示で、購入自体は完了しています
- 購入できたかは PC の `mediator-buyer` のログで確かめます。`You bought a product of ...` に続いて `File downloaded successfully` と `Verification result: true` が出れば、データが simple-storage (:3000) から届いています

## 成功例

- スマホから iot-market-ui ホームが開く
- 商品ページから購入動線まで進める
- MetaMask モバイル経由で購入確認画面に進める

- `mediator-buyer` のログに購入とダウンロードの行が出る

接続できない場合や購入が進まない場合は、以下のトラブル項目を確認してください。

## トラブル時

- 症状: スマホからアクセスできない
  - 確認: PC とスマホが同じネットワークか
  - 確認: PC 側のファイアウォールで遮断されていないか
  - 確認: PC の LAN IP が変わっていないか
- 症状: 商品ページが HTTP 500 になる
  - 確認: `iot-market-ui/.env.local` の `VITE_RPC_URL` が、起動中の Hardhat ノード (`8545`) を指しているか
  - 確認: 接続先が他人の IP や `8546` など誤った値になっていないか
  - 詳しくは [トラブルシュート](../operations/troubleshooting.md) の「商品ページが 500」項目を参照
- 症状: 購入操作が進まない / MetaMask にネットワークを追加できない
  - 確認: MetaMask モバイルの in-app browser を使っているか
  - 確認: MetaMask の RPC とノードの公開設定が一致しているか (`--hostname 0.0.0.0` + LAN IP)
  - 詳しくは [トラブルシュート](../operations/troubleshooting.md) の「MetaMask にネットワークを追加できない」項目を参照
- 症状: 購入の取引が失敗する (revert) / `mediator-buyer` に `You bought a product of` が出ない
  - 確認: MetaMask モバイルで選んでいるアカウントが Account #2 か (Account #1 と #2 以外は公開鍵が登録されていないため購入できない。Account #1 で買ったデータは `mediator-buyer` ではなく `mediator-owner` に届く)
  - 確認: その商品を、同じアカウントですでに購入していないか (1.3 で買った商品は、もう一度は買えない。まだ買っていない `Product deployed` のアドレスを使う)
  - 対処: [最短起動 (スタックを動かす)](../setup/quickstart.md#metamask-のローカルチェーン設定) と同じ Account #2 の Private Key をインポートし、そのアカウントで購入し直す
  - 詳しくは [トラブルシュート](../operations/troubleshooting.md) の「購入できない」項目を参照

## 次に進む

次は Part 2 の 2.1 です。[検知イベントだけを共有する](webcam-event-sharing.md) と [防災イベントを共有する](environment-disaster.md) のどちらか 1 つを選びます ([ハンズオン](index.md#21-イベント共有--生データではなく結果だけ-stage-0))。

- 2.1 は publisher を使い、最短起動のスタックは使いません。
- 先に、最短起動の IPFS を止めます (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`)。IPFS と publisher は、どちらもポート 8080 を使うためです。
- 最短起動のフロントエンド (ターミナル 3、ポート 5173) も Ctrl+C で止めます。2.4 の [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) の Step 6 で、iot-market-ui を 5173 番で起動し直すためです。
- 最短起動のほかのプロセスも、止めて構いません。

ここで Part 1 を終える場合は、[ハンズオン](index.md#part-1-の成功判定) の Part 1 の成功判定を確かめます。

## 参考文献

[1] MetaMask, "MetaMask," <https://metamask.com/>

[2] Vite, "Vite," <https://vite.dev/>
