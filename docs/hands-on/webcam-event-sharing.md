# 検知イベントだけを共有する

[USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) で作ったイベントを、同意 (consent) の JSON (Consent VC に相当) で共有可否を制御しながら送信します。

> **やること**: 検知イベントを共有基盤に送る + purpose に応じた allow/deny を見る
>
> **前提**: Part 1 (1.1〜1.3) を済ませていること (疑似データで進めるので、カメラが無くても進められます)
>
> **起動しておくもの**: なし。このページで publisher を起動します。最短起動の IPFS は止めておきます (ポート 8080 が重なるため)
>
> **使うもの**: PC のみ (疑似データで進めるので、USB ウェブカメラは使いません)
>
> **所要時間**: 約 30〜45 分

!!! note "このページの位置付け"
    - Part 2 の 2.1 (Stage 0) です ([ハンズオン](index.md#21-イベント共有--生データではなく結果だけ-stage-0))。2.1 の 2 ページのうち、どちらか 1 つを選べば十分です。もう 1 つは [防災イベントを共有する](environment-disaster.md) です。
    - 画面下の「次へ」は、同じグループの別の選択肢を指します。進む先は、このページの「次に進む」に従ってください。
    - このページの「Phase 1」「Phase 2」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: Part 1 の 1.3 ([ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路))。1.4 は任意です
    - 次のページ: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (2.2)

このハンズオン は、既存の [USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) を発展させた **Phase 2: Event / Intelligence Sharing** の例です。  
Phase 1 では、USBウェブカメラで `person_detected` や `possible_littering` を検知し、イベントファイルを生成して、商品として登録されるところまで確認しました。  
このページでは、その次の段階として、**検知イベントをデータ共有基盤へ送って、同意 (consent) の JSON (Consent VC に相当) に基づいて共有可否を制御する**流れを試します。

パイプライン:

`USB webcam -> webcam-bridge -> event -> Publisher -> Consent VC check -> Platform API / Audit Log`

webcam-bridge 自体は publisher へは送りません (mediator-owner 用の `.txt` を書き出します)。このページでは、bridge が作るのと同じ形のイベントを curl や mosquitto_pub で送ります。

## 最短ルート

最初は次の 4 手順で十分です。

1. publisher を起動する
2. `consent_possible_littering.json` を登録する
3. `purpose = community_cleaning` で `possible_littering` を送る
4. `/platform/ingest` と `/audit/logs` を確認する

その後の分岐:

- 許可されるケースだけ確認したい場合: `allowed` を確認したところで終えて構いません
- 同意 (consent) による制御まで理解したい場合: `advertising` を送って `denied` も確認します
- MQTT 経路まで見たい場合: 最後に `mosquitto_pub` を使います

## このページで分かること

- Phase 1 の検知イベントを Phase 2 の共有イベントとして扱う方法
- `possible_littering` を共有するときに何を残し、何を送らないか
- `allowed` / `denied` と監査ログの関係

次の図は、このページで扱うデータの流れです。

```mermaid
flowchart LR
  subgraph EDGE["エッジ (PC)"]
    CAM["USB カメラ<br>映像は外に出さない"]
    BR["webcam-bridge<br>possible_littering を検知"]
    EV["イベント JSON<br>(このページでは疑似データ)"]
  end
  BRK["iw3ip-mosquitto<br>(MQTT ブローカー)"]
  subgraph PUB["publisher (localhost:8080)"]
    SIM["POST /simulate/publish<br>purpose を指定する"]
    MQ["MQTT の購読<br>purpose は既定の research"]
    CHK{"dataset_id と purpose が<br>登録した consent に合うか"}
    ING["/platform/ingest<br>(共有する)"]
    DEN["共有しない<br>no_matching_consent"]
    AUD["/audit/logs<br>allow / deny を記録"]
  end
  CAM --> BR --> EV
  EV -->|"curl (HTTP)"| SIM
  EV -->|"mosquitto_pub"| BRK --> MQ
  SIM --> CHK
  MQ --> CHK
  CHK -->|"allowed"| ING
  CHK -->|"denied"| DEN
  ING --> AUD
  DEN --> AUD
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class ING allow
  class DEN deny
```

カメラの映像は PC から出ず、publisher に届くのはイベントの JSON だけです。HTTP と MQTT のどちらで送っても、同じ判定を通ります。MQTT では `purpose` を付けられないため、publisher の既定値 `research` が使われます。`research` は登録した consent で許可されているので、手順 7 の送信は `allow` として記録されます。

## つまずきやすい点

- Phase 1 のイベント生成と、Phase 2 の共有判定を同じ処理だと思いやすい
- `purpose` を変えるだけで結果が変わる理由が見えにくい
- `/platform/ingest` だけ見ていると `denied` ケースを見落とす

## 必要な環境

- [Home Assistant のデータを取り込む (HA SSI Publisher)](ha-ssi-publisher.md) を起動できる
- Docker / Docker Compose が使える
- [最短起動 (スタックを動かす)](../setup/quickstart.md) の IPFS を起動したままの場合は、先に止めておく (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`)。IPFS と publisher がどちらもポート 8080 を使うためです
- `curl` が使える

対応するサンプルファイル:

- `examples/consent_possible_littering.json`
- `examples/payload_possible_littering.json`

演習用プログラム:

- [問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/problem_program.py)
- [解答用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/answer_program.py)
- [演習説明](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/README.md)

この演習では、`possible_littering` イベントを `/simulate/publish` に送るコードを書きます。  
問題用プログラムでは、Phase 1 の検知イベントが Phase 2 では「条件付き共有イベント」へ変わることを確認できます。

## シナリオ

地域のカメラでポイ捨ての可能性が検知されたとします。  
このとき、次のような考え方を取ります。

- カメラ映像そのものは共有しない
- 代わりに `possible_littering` イベントだけを共有する
- 地域美化や研究目的なら共有してよい
- 広告目的では共有したくない

ここで共有するイベントは、たとえば次のような JSON です。

```json
{
  "event_type": "possible_littering",
  "data": {
    "camera_id": "webcam-401",
    "location": "park-north",
    "object_class": "bottle",
    "confidence": 0.87
  },
  "ts": "2026-03-08T11:00:00Z",
  "source": "edge_inference"
}
```

このイベントは、`homeassistant/event/possible_littering` に送ると、Publisher 側で `dataset_id = home/event/possible_littering` に正規化されます。

同じ内容は、ソースコードリポジトリの `examples/payload_possible_littering.json` にも入っています。

## Phase 2: イベント共有の前提を整える

### 1. サービス起動

ソースコードリポジトリで次を実行します。`PLATFORM_INGEST_READ_ENABLED=true` は、蓄積されたデータを確認するための `GET /platform/ingest` を有効にする指定です。この API は認証なしで全件を返すデモ用の機能で、指定しない場合は無効 (404) です。Part 2 の Stage 3 (データ閲覧者の認証) 以降では、読み出しに VC を提示して得るトークンを使います。

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml up --build -d
```

ヘルスチェック:

```bash
curl http://localhost:8080/health
```

期待結果:

```json
{"status":"ok","service":"publisher"}
```

### 2. このハンズオン 用の同意 (consent) の JSON を登録する (Consent VC に相当)

内容は Consent VC に相当しますが、ここでは JSON を `/consents` に直接登録し、VC の署名は検証しません。VC を使うのは次の 2.2 からです。

このハンズオン では、`home/event/possible_littering` を `community_cleaning` と `research` の目的でのみ許可します。

同じ内容は、ソースコードリポジトリの `examples/consent_possible_littering.json` にも入っています。

```bash
curl -X POST http://localhost:8080/consents \
  -H 'Content-Type: application/json' \
  -d '{
    "vc_id": "consent-littering-001",
    "subject_did": "did:example:park-community",
    "dataset_id": "home/event/possible_littering",
    "allowed_purposes": ["community_cleaning", "research"],
    "retention_days": 14,
    "reshare_allowed": false,
    "valid_from": "2026-02-01T00:00:00Z",
    "valid_to": "2030-12-31T23:59:59Z",
    "signature": "PLACEHOLDER"
  }'
```

期待結果:

```json
{"status":"stored", ...}
```

`...` の部分には、登録した consent の内容 (`"consent":{...}`) が入ります。

確認:

```bash
curl http://localhost:8080/consents
```

!!! note "先に HA Demo Simulator を済ませている場合"
    [実機なしで一連を動かす (HA Demo Simulator)](ha-demo-simulator.md) で登録した `ha-demo-consent-littering-001` も、同じ `home/event/possible_littering` を `community_cleaning` と `research` で許可しています。consent はページをまたいで残るため、この consent が残っていると、手順 3 は手順 2 の登録に関係なく `allowed` になります。どちらの consent に一致したかは、監査ログ (手順 6) の行の `subject_did` で分かります。手順 2 の consent なら `did:example:park-community`、HA Demo の consent なら `did:example:ha-demo-park-community` です。手順 2 の consent で判定されることを確かめたい場合は、先に `curl -X DELETE http://localhost:8080/consents/ha-demo-consent-littering-001` で削除します。

`possible_littering` の共有判定に必要な準備が整いました。同じイベントを 2 つの目的で送り、`allowed` / `denied` を比較します。

## Phase 2: allowed と denied を比較する

### 3. 許可されるケースを再現する

`purpose = community_cleaning` として、ポイ捨てイベントを疑似投入します。

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/possible_littering",
    "payload":{
      "event_type":"possible_littering",
      "data":{
        "camera_id":"webcam-401",
        "location":"park-north",
        "object_class":"bottle",
        "confidence":0.87
      },
      "ts":"2026-03-08T11:00:00Z",
      "source":"edge_inference"
    },
    "purpose":"community_cleaning"
  }'
```

期待結果:

```json
{"status":"allowed","dataset_id":"home/event/possible_littering"}
```

### 4. Platform API に届いた内容を確認する

```bash
curl http://localhost:8080/platform/ingest
```

確認ポイント:

- `dataset_id` が `home/event/possible_littering`
- `purpose` が `community_cleaning`
- `payload.message_type` が `event`
- `payload.payload.event_type` が `possible_littering`

### 5. 拒否されるケースを再現する

同じイベントを `advertising` 目的で送ります。

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/possible_littering",
    "payload":{
      "event_type":"possible_littering",
      "data":{
        "camera_id":"webcam-401",
        "location":"park-north",
        "object_class":"bottle",
        "confidence":0.87
      },
      "ts":"2026-03-08T11:01:00Z",
      "source":"edge_inference"
    },
    "purpose":"advertising"
  }'
```

期待結果:

```json
{"status":"denied","dataset_id":"home/event/possible_littering","reason":"no_matching_consent"}
```

### 6. 監査ログを確認する

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

監査ログは新しい順に並びます。監査ログはページをまたいで残るため、件数を多くすると、前のページで送ったイベントの行も混ざります。ここでは、手順 3 と手順 5 の 2 行が先頭にあることを確かめます。

確認ポイント:

- `allow` と `deny` の両方が記録される
- `dataset_id` が `home/event/possible_littering`
- `purpose` が `community_cleaning` または `advertising`
- `message_hash` が記録される
- `allow` の行の `subject_did` が `did:example:park-community` (手順 2 の consent に一致した。`did:example:ha-demo-park-community` の場合は、手順 2 の注意を参照)

### 演習用プログラムで同じ送信を試す

手順 3 と手順 5 の送信を、Python で書きます。[問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/problem_program.py) の `TODO 1` (`build_publish_request()`) を完成させ、ソースコードリポジトリで実行します。`--purpose` で目的を変えられます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/phase2_webcam_event_sharing/problem_program.py --purpose community_cleaning
python3 examples/hands_on/phase2_webcam_event_sharing/problem_program.py --purpose advertising
```

期待結果 (1 つ目、2 つ目の順):

```json
{
  "status": "allowed",
  "dataset_id": "home/event/possible_littering"
}
{
  "status": "denied",
  "dataset_id": "home/event/possible_littering",
  "reason": "no_matching_consent"
}
```

`TODO 1` が残ったままだと `NotImplementedError` で止まります。うまくいかないときは、`problem_program.py` を `answer_program.py` に替えて同じコマンドを実行し、解答と比べます。

最後に MQTT 経路でも同じ共有を試します。

## Phase 2: MQTT 経路でも同じ判定を確認する

### 7. MQTT 経路でも試す

```bash
docker exec -i iw3ip-mosquitto mosquitto_pub \
  -h localhost -p 1883 \
  -t homeassistant/event/possible_littering \
  -m '{"event_type":"possible_littering","data":{"camera_id":"webcam-401","location":"park-north","object_class":"bottle","confidence":0.87},"ts":"2026-03-08T11:02:00Z","source":"edge_inference"}'
```

その後、監査ログを再確認します。先頭 (いちばん新しい行) が、いま送ったイベントです。

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

## Phase 1 から何が発展したのか

Phase 1 の USBウェブカメラサンプルでは、主な関心は次の流れでした。

1. カメラで状況を検知する
2. イベントファイルを作る
3. 商品として登録する

この Phase 2 では、関心が次へ移ります。

1. エッジでイベントを生成する
2. そのイベントを共有してよいか判定する
3. 許可されたものだけを共有する
4. 共有履歴を監査ログに残す


## 成功判定

- `home/event/possible_littering` がイベント共有として扱われる
- `community_cleaning` では `allowed` になる
- `advertising` では `denied` になる
- 許可されたイベントが `/platform/ingest` に届く
- `/audit/logs` に `allow` / `deny` が残る

## 発展の方向

1. `person_detected` と `possible_littering` を組み合わせて共有条件を変える
2. 地域美化、研究、自治体連携などで共有先を分ける
3. 映像本体は非共有、イベントだけ共有するポリシーを明示する
4. スマホ閲覧アプリと連携して、イベントの一覧表示や通知へつなげる

## 次に進む

2.1 は 1 つ選べば十分です。次は 2.2 の [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) です ([ハンズオン](index.md#22-同意-consent-vc-を入れる-stage-1))。

- publisher は動かしたままで構いません。次のページの手順 1 で、`ssi-wallet` プロファイルを付けて起動し直します。
- 最短起動の IPFS は止めたままにします。IPFS と publisher は、どちらもポート 8080 を使うためです。
- Stage 1 を済ませたら、このページの下の補論も試せます。

ここで終える場合は、`cd ~/program/Blockchain_IoT_Marketplace && docker compose -f infra/docker-compose.yml down` で publisher を止めます。

## 補論: ウォレットモードによる認可

この補論は任意です。[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (Stage 1) を使うので、Stage 1 を済ませてから試します。Stage 1 のあとで、このページに戻って試しても構いません。

本編では `consent_possible_littering.json` を `/consents` に POST して
ポリシーを登録しました。これは「同意の記録を平文 JSON でサーバに置く」
方式です。**同じ認可を、参加者がスマホで保持する VC を提示する形**
で扱う発展が、[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) です。

### 何が等価で何が違うのか

| 観点 | 本編 (`/consents` JSON 登録) | Wallet モード (Stage 1: ConsentVC) |
| --- | --- | --- |
| 認可の保持者 | publisher サーバ | スマホウォレット |
| 認可の伝達 | JSON POST | OID4VP 提示 (QR/Deeplink) |
| 期間 | `valid_to` の TTL | 提示ごとに短命 PolicyToken (5 分・単回) |
| 撤回 | `/consents` から削除 | wallet で破棄 (revoke は未実装) |
| 監査 | `purpose` / `dataset_id` を記録 | `holder_did` / `vc_hash` も記録 |

どちらも `dataset_id` と `purpose` で判定しますが、判定の時点が違います。
本編は送信のたびに consent と照合し、Wallet モードは提示の時点で VC の
`allowed_purposes` と照合します。ingest では、トークンと `dataset_id` だけを
確かめます。ほかの差は「同意者の身元が VC で裏付けられるか」と「同意の伝達経路」です。

### 試す手順 (概要)

PolicyToken は 1 回使うと無効になるため、連続する MQTT イベントすべてを
wallet 経由で認可する使い方には向きません。ここでは **1 件のイベントだけ
curl で送る**ことを勧めます。

スマホのウォレットは PC の `localhost` に届かないため、以下の URL では `<HOST_IP>` を PC の LAN IP に置き換えて PC ブラウザで開きます (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。

まず `ssi-wallet` プロファイルを付けて起動し直します。`PLATFORM_INGEST_READ_ENABLED=true` は、ingest した行を `GET /platform/ingest` で見たい場合に付けます。Stage 1 の手順 1 で publisher を起動し直しているので、本編で書き込んだ行はすでに残っていません。

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ssi-wallet up --build -d
```

1. [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) の §4〜§5 と同じ手順で、
   `dataset_id=home/event/possible_littering` を指定して ConsentVC を
   発行・提示し PolicyToken を取得 (許可 purpose は `community_cleaning` /
   `research` / `planning` のいずれか)。ConsentVC の発行:
   ```
   http://<HOST_IP>:8080/issuer/offer?type=ConsentVC&dataset_id=home/event/possible_littering&purpose=community_cleaning
   ```
   ウォレットで受領したあと、提示:
   ```
   http://<HOST_IP>:8080/verifier/request?dataset_id=home/event/possible_littering&purpose=community_cleaning
   ```
   PolicyToken は publisher のログの `policy_token_issued` 行にある `token=` の後ろの値です。コピーして `POLICY` に入れます (有効期限 5 分):
   ```bash
   cd ~/program/Blockchain_IoT_Marketplace
   docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep policy_token_issued | tail -n 1
   ```
   表示された `token=` の後ろの値で `<token= の後ろの値>` を置き換えて実行します。
   ```bash
   POLICY='<token= の後ろの値>'
   ```
   期限 (5 分) を過ぎた場合や `policy_token_expired` が返る場合は、提示をやり直し、上のコマンドで出た最後の行の `token=` の値を使います。
2. PolicyToken を Bearer に付けて、本編と同じ形のイベントを 1 件 ingest:
   ```bash
   curl -X POST http://localhost:8080/platform/ingest \
     -H "Authorization: Bearer $POLICY" \
     -H "Content-Type: application/json" \
     -d '{
       "dataset_id":"home/event/possible_littering",
       "purpose":"community_cleaning",
       "event_type":"possible_littering",
       "data":{"camera_id":"webcam-401","location":"park-north","object_class":"bottle","confidence":0.87},
       "ts":"2026-04-28T11:02:00Z",
       "source":"edge_inference"
     }'
   ```
3. `/audit/logs` で `reason=policy_token_consumed:<jti>` を確認

終わったら、publisher を止めます。`--profile ssi-wallet` を付けないと、このプロファイルで起動した `iw3ip-verifier-sidecar` が動いたまま残ります。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

### 補足

- 本編の `dataset_id=home/event/possible_littering` 用 ConsentVC PD
  ([consent-possible-littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/consent-possible-littering.json))
  が publisher に登録済で、本編と全く同じイベント形式 (camera_id /
  location / object_class) を wallet 経由で ingest できます
- MQTT 連続フローを wallet で回すには **TTL 内は何度でも使える M2M トークン
  (ServiceVC)** が必要で、これは [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md)
  で扱います

### 関連

- 読み出し側を VC で保護するフロー: [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md)
