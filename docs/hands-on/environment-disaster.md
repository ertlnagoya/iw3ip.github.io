# 防災イベントを共有する

河川のセンサがエッジで判定した防災イベントを、同意の条件に従って共有する例です。

> **やること**: 疑似データで防災イベントを生成 → 共有 → 観察
>
> **前提**: Part 1 (1.1〜1.3) を済ませていること (疑似データで進めるので、カメラが無くても進められます)
>
> **起動しておくもの**: なし。このページで publisher を起動します。最短起動の IPFS は止めておきます (ポート 8080 が重なるため)
>
> **使うもの**: PC のみ
>
> **所要時間**: 約 30〜45 分

!!! note "このページの位置付け"
    - Part 2 の 2.1 (Stage 0) です ([ハンズオン](index.md#21-イベント共有--生データではなく結果だけ-stage-0))。2.1 の 2 ページのうち、どちらか 1 つを選べば十分です。もう 1 つは [検知イベントだけを共有する](webcam-event-sharing.md) です。
    - このページの「Phase 1」「Phase 2」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: Part 1 の 1.3 ([ハンズオン](index.md#13-マーケットプレイスで売買-v1-経路))。1.4 は任意です
    - 次のページ: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (2.2)

このハンズオン では、**Phase 2: Event / Intelligence Sharing** を最小構成で試します。

既存の HA SSI Publisher をもとに、疑似データで次の流れを再現します。

`疑似センサ / エッジ推論 -> 防災イベント -> Consent VC 判定 -> 共有 / 拒否 -> 監査ログ`

## 最短ルート

最初は次の 4 手順で十分です。

1. publisher を起動する
2. `consent_flood_risk_high.json` を登録する
3. `purpose = disaster_response` で `flood_risk_high` を送る
4. `/platform/ingest` と `/audit/logs` を確認する

その後の分岐:

- 許可だけ確認したい場合: `allowed` を確認したところで終えて構いません
- Consent の意味まで確認したい場合: `advertising` を送って `denied` も確認します
- MQTT 経路まで見たい場合: 最後に `mosquitto_pub` で同じイベントを送ります

## このページで分かること

- Phase 2 で「生データ共有」から「イベント共有」へ移る意味
- `flood_risk_high` を `allowed` / `denied` に分ける条件
- `/platform/ingest` と `/audit/logs` の見方

次の図は、publisher がイベントを共有するかどうかを決める流れです。

```mermaid
flowchart TB
  IN["イベントを受け取る<br>topic: homeassistant/event/flood_risk_high"]
  NORM["dataset_id に変換する<br>home/event/flood_risk_high"]
  Q1{"同じ dataset_id の<br>consent が登録されているか"}
  Q2{"purpose が<br>allowed_purposes に入っているか"}
  Q3{"いまが valid_from から<br>valid_to の間か"}
  OK["allowed<br>/platform/ingest に転送"]
  NG["denied<br>reason: no_matching_consent"]
  AUD["/audit/logs<br>allow / deny を記録"]
  IN --> NORM --> Q1
  Q1 -->|"はい"| Q2
  Q1 -->|"いいえ"| NG
  Q2 -->|"はい"| Q3
  Q2 -->|"いいえ"| NG
  Q3 -->|"はい"| OK
  Q3 -->|"いいえ"| NG
  OK --> AUD
  NG --> AUD
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class OK allow
  class NG deny
```

このページの consent では、`disaster_response` は許可され、`advertising` は「purpose が allowed_purposes に入っているか」の判定で拒否されます。MQTT で送ったイベントには `purpose` が無いため、publisher の既定値 `research` で判定されます。

## つまずきやすい点

- `dataset_id` と `event_type` の対応が頭の中で混ざりやすい
- 登録した consent の `allowed_purposes` と送信時の `purpose` が一致しないと拒否される
- `allowed` の結果は `/platform/ingest`、`denied` の結果は `/audit/logs` と、確認先が分かれている

## 必要な環境

- [Home Assistant のデータを取り込む (HA SSI Publisher)](ha-ssi-publisher.md) を起動できる
- Docker / Docker Compose が使える
- [最短起動 (スタックを動かす)](../setup/quickstart.md) の IPFS を起動したままの場合は、先に止めておく (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`)。IPFS と publisher がどちらもポート 8080 を使うためです
- `curl` が使える

このハンズオン は、ソースコードリポジトリ `Blockchain_IoT_Marketplace` の `main` ブランチを使います。

対応するサンプルファイル:

- `examples/consent_flood_risk_high.json`
- `examples/payload_flood_risk_high.json`

演習用プログラム:

- [問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/problem_program.py)
- [解答用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/answer_program.py)
- [演習説明](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/README.md)

この演習では、`flood_risk_high` イベントを `/simulate/publish` に送るリクエストを完成させます。  
問題用プログラムでは、同じイベントでも `purpose` によって `allowed` / `denied` が変わることをコードで確かめます。

## シナリオ

河川近くのエッジセンサが、水位上昇や周辺情報から `flood_risk_high` というイベントを生成したとします。  
このとき、自治体の防災対応や研究目的には共有してよいが、広告目的には共有したくないとします。

ここでは、センサの時系列ではなく、判定結果の次のようなイベントを共有します。ただし、この例のイベントには、判定したときの水位 `water_level_m` も入っています。

```json
{
  "event_type": "flood_risk_high",
  "data": {
    "sensor_id": "river-west-01",
    "location": "west_river_area",
    "water_level_m": 1.82,
    "severity": "high"
  },
  "ts": "2026-03-08T10:15:05Z",
  "source": "edge_inference"
}
```

このイベントは、`homeassistant/event/flood_risk_high` に送ると、Publisher 側で `dataset_id = home/event/flood_risk_high` に正規化されます。

同じ内容は、ソースコードリポジトリの `examples/payload_flood_risk_high.json` にも入っています。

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

このハンズオン では、`home/event/flood_risk_high` を `disaster_response` と `research` の目的でのみ許可します。

同じ内容は、ソースコードリポジトリの `examples/consent_flood_risk_high.json` にも入っています。

```bash
curl -X POST http://localhost:8080/consents \
  -H 'Content-Type: application/json' \
  -d '{
    "vc_id": "consent-flood-risk-001",
    "subject_did": "did:example:river-community",
    "dataset_id": "home/event/flood_risk_high",
    "allowed_purposes": ["disaster_response", "research"],
    "retention_days": 30,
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

確認:

```bash
curl http://localhost:8080/consents
```

!!! note "先に HA Demo Simulator を済ませている場合"
    [実機なしで一連を動かす (HA Demo Simulator)](ha-demo-simulator.md) で登録した `ha-demo-consent-flood-001` も、同じ `home/event/flood_risk_high` を `disaster_response` と `research` で許可しています。consent はページをまたいで残るため、この consent が残っていると、手順 3 は手順 2 の登録に関係なく `allowed` になります。どちらの consent に一致したかは、監査ログ (手順 6) の行の `subject_did` で分かります。手順 2 の consent なら `did:example:river-community`、HA Demo の consent なら `did:example:ha-demo-river-community` です。手順 2 の consent で判定されることを確かめたい場合は、先に `curl -X DELETE http://localhost:8080/consents/ha-demo-consent-flood-001` で削除します。

`flood_risk_high` の共有判定に必要な準備が整いました。同じイベントを 2 つの目的で送り、結果を比較します。

## Phase 2: allowed と denied を比較する

### 3. 許可されるケースを再現する

`purpose = disaster_response` として、防災イベントを疑似投入します。

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/flood_risk_high",
    "payload":{
      "event_type":"flood_risk_high",
      "data":{
        "sensor_id":"river-west-01",
        "location":"west_river_area",
        "water_level_m":1.82,
        "severity":"high"
      },
      "ts":"2026-03-08T10:15:05Z",
      "source":"edge_inference"
    },
    "purpose":"disaster_response"
  }'
```

期待結果:

```json
{"status":"allowed","dataset_id":"home/event/flood_risk_high"}
```

### 4. Platform API に届いた内容を確認する

許可された場合、Publisher 内のダミー Platform API に転送されます。

```bash
curl http://localhost:8080/platform/ingest
```

確認ポイント:

- `dataset_id` が `home/event/flood_risk_high`
- `purpose` が `disaster_response`
- `payload.message_type` が `event`
- `payload.payload.event_type` が `flood_risk_high`

### 5. 拒否されるケースを再現する

今度は同じイベントを `advertising` 目的で送ります。

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/flood_risk_high",
    "payload":{
      "event_type":"flood_risk_high",
      "data":{
        "sensor_id":"river-west-01",
        "location":"west_river_area",
        "water_level_m":1.82,
        "severity":"high"
      },
      "ts":"2026-03-08T10:16:05Z",
      "source":"edge_inference"
    },
    "purpose":"advertising"
  }'
```

期待結果:

```json
{"status":"denied","dataset_id":"home/event/flood_risk_high","reason":"no_matching_consent"}
```

### 6. 監査ログを確認する

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

監査ログは新しい順に並びます。監査ログはページをまたいで残るため、件数を多くすると、前のページで送ったイベントの行も混ざります。ここでは、手順 3 と手順 5 の 2 行が先頭にあることを確かめます。

確認ポイント:

- `allow` と `deny` の両方が記録される
- `dataset_id` が `home/event/flood_risk_high`
- `purpose` が `disaster_response` または `advertising`
- `message_hash` が記録される
- `allow` の行の `subject_did` が `did:example:river-community` (手順 2 の consent に一致した。`did:example:ha-demo-river-community` の場合は、手順 2 の注意を参照)

### 演習用プログラムで同じ送信を試す

手順 3 と手順 5 の送信を、Python で書きます。[問題用プログラム](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/problem_program.py) の `TODO 1` (`build_publish_request()`) を完成させ、ソースコードリポジトリで実行します。`--purpose` で目的を変えられます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/phase2_environment_disaster/problem_program.py --purpose disaster_response
python3 examples/hands_on/phase2_environment_disaster/problem_program.py --purpose advertising
```

期待結果 (1 つ目、2 つ目の順):

```json
{
  "status": "allowed",
  "dataset_id": "home/event/flood_risk_high"
}
{
  "status": "denied",
  "dataset_id": "home/event/flood_risk_high",
  "reason": "no_matching_consent"
}
```

`TODO 1` が残ったままだと `NotImplementedError` で止まります。うまくいかないときは、`problem_program.py` を `answer_program.py` に替えて同じコマンドを実行し、解答と比べます。

最後に MQTT 経路でも確認します。

## Phase 2: MQTT 経路でも同じ判定を確認する

### 7. MQTT 経路でも試す

MQTT 経由でも同じイベント共有を再現できます。

```bash
docker exec -i iw3ip-mosquitto mosquitto_pub \
  -h localhost -p 1883 \
  -t homeassistant/event/flood_risk_high \
  -m '{"event_type":"flood_risk_high","data":{"sensor_id":"river-west-01","location":"west_river_area","water_level_m":1.82,"severity":"high"},"ts":"2026-03-08T10:17:05Z","source":"edge_inference"}'
```

その後、もう一度監査ログを確認します。先頭 (いちばん新しい行) が、いま送ったイベントです。

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

## 成功判定

このハンズオン では、次を確認できれば成功です。

- `home/event/flood_risk_high` がイベント共有として扱われる
- `disaster_response` では `allowed` になる
- `advertising` では `denied` になる
- 許可されたイベントは `/platform/ingest` に届く
- 許可・拒否の両方が `/audit/logs` に残る

## 何が Phase 2 なのか

Phase 1 では、温度や電力のようなデータ共有を中心に見ました。  
このハンズオン では、その次の段階として、**生データそのものではなく、エッジで解釈されたイベントを共有する**ことを扱いました。

重点は次のように変わっています。

- Phase 1: `state` や生データ中心
- Phase 2: `event` や推論結果中心

## さらに発展させるなら

1. `high_co2` や `abnormal_vibration` も同じ流れで追加する
2. 水位 (`water_level_m`) をイベントから外し、判定結果だけを共有するポリシーを作る (今の例のイベントには水位が入っています)
3. 地図表示や通知アプリと連携する
4. 複数の共有先ごとに Consent VC を分ける

## 次に進む

2.1 は 1 つ選べば十分です。次は 2.2 の [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) です ([ハンズオン](index.md#22-同意-consent-vc-を入れる-stage-1))。

- publisher は動かしたままで構いません。次のページの手順 1 で、`ssi-wallet` プロファイルを付けて起動し直します。
- 最短起動の IPFS は止めたままにします。IPFS と publisher は、どちらもポート 8080 を使うためです。
- Stage 1 を済ませたら、このページの下の補論も試せます。

ここで終える場合は、`cd ~/program/Blockchain_IoT_Marketplace && docker compose -f infra/docker-compose.yml down` で publisher を止めます。

## 補論: ウォレットモードによる認可

この補論は任意です。[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (Stage 1) を使うので、Stage 1 を済ませてから試します。Stage 1 のあとで、このページに戻って試しても構いません。

本編では `consent_flood_risk_high.json` を `/consents` に POST して
ポリシー登録しました。これは「同意の記録を平文 JSON でサーバに置く」
方式です。**同じ認可を、住民や観測者がスマホで保持する VC を提示する形**
で扱う発展が、[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) です。
publisher 側には `home/event/flood_risk_high` (本編と同じ) と
`home/env/flood_risk_high` の両方の ConsentVC PD が登録されており、
本編と同じ `dataset_id` で災害イベントを wallet 経由で認可できます。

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

1. ConsentVC を発行 (本編と同じ dataset を直接使う):
   ```
   http://<HOST_IP>:8080/issuer/offer?type=ConsentVC&dataset_id=home/event/flood_risk_high&purpose=disaster_response
   ```
   (許可 purpose は `disaster_response` / `safety` / `emergency_planning`)
2. ウォレットで受領 → 提示:
   ```
   http://<HOST_IP>:8080/verifier/request?dataset_id=home/event/flood_risk_high&purpose=disaster_response
   ```
3. PolicyToken を取得し、本編と同じ形のイベントを 1 件 ingest。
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
   ```bash
   curl -X POST http://localhost:8080/platform/ingest \
     -H "Authorization: Bearer $POLICY" \
     -H "Content-Type: application/json" \
     -d '{
       "dataset_id":"home/event/flood_risk_high",
       "purpose":"disaster_response",
       "event_type":"flood_risk_high",
       "data":{"sensor_id":"river-west-01","location":"west_river_area","water_level_m":1.82,"severity":"high"},
       "ts":"2026-04-28T10:17:05Z",
       "source":"edge_inference"
     }'
   ```
4. `/audit/logs` で `reason=policy_token_consumed:<jti>` を確認

終わったら、publisher を止めます。`--profile ssi-wallet` を付けないと、このプロファイルで起動した `iw3ip-verifier-sidecar` が動いたまま残ります。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

### 補足

- 本編の `dataset_id=home/event/flood_risk_high` 用 ConsentVC PD
  ([consent-event-flood-risk-high.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/consent-event-flood-risk-high.json))
  が publisher に登録されており、本編とまったく同じイベント形式
  (sensor_id / water_level_m / severity) を wallet 経由で
  ingest できます。
- MQTT 連続フローを wallet で回すには **TTL 内は何度でも使える M2M トークン
  (ServiceVC)** が必要で、これは [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md)
  で扱います。

### 関連

- 読み出し側を VC で保護するフロー: [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md)
