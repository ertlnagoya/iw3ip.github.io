# 実機なしで一連を動かす (HA Demo Simulator)

実機なしで Home Assistant の `demo` モードを使い、データの発生から共有までを最小構成で動かすページです。最初に試すのに向いています。

> **やること**: Home Assistant の demo データを publisher へ流し、ブラウザから観察する
>
> **前提**: [事前準備 (ツールのインストール)](../setup/prerequisites.md) が済んでいること。[最短起動 (スタックを動かす)](../setup/quickstart.md) は不要です
>
> **起動しておくもの**: なし。このページで publisher と Home Assistant を起動します。最短起動の IPFS が動いている場合は止めておきます (下の [必要な環境](#必要な環境) を参照)
>
> **使うもの**: PC のみ (Docker が動けば可)
>
> **所要時間**: 約 20 分 (任意の節は含みません)

!!! note "このページの位置付け"
    - Part 1 の 1.1 です ([ハンズオン](index.md#11-まず動かす--実機なしで全体像を確認する))。ハンズオンの最初のページです。
    - このページの「Phase 1〜3」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: [事前準備 (ツールのインストール)](../setup/prerequisites.md)
    - 次のページ: [最短起動 (スタックを動かす)](../setup/quickstart.md) (1.2 でカメラを使う場合)。1.2 で HA SSI Publisher を選ぶ場合は、直接 [Home Assistant のデータを取り込む (HA SSI Publisher)](ha-ssi-publisher.md) に進みます。

## 目的

実機なしで Home Assistant と IW3IP の連携を試すための、最小構成のシミュレーション環境を動かします。

Home Assistant の `demo` エンティティを使い、次の流れをローカル PC 上で再現します。

`Home Assistant demo -> MQTT -> (任意 Node-RED) -> Data Publisher -> Platform API / Audit Log`

このページでは、Phase 1 の状態共有、Phase 2 のイベント共有、Phase 3 の assistant 実行までを同じ環境で確認します。

次の図は、このページで動かすデータの流れです。

```mermaid
flowchart TB
  HA["Home Assistant demo<br>script (mqtt.publish)"] -->|"homeassistant/state/...<br>homeassistant/event/..."| MQ["mosquitto<br>(MQTT :1883)"]
  MQ --> PUB["publisher (:8080)<br>受け取り、正規化する"]
  SIM["curl<br>POST /simulate/publish"] -->|"purpose を指定する"| PUB
  PUB --> CHK{"一致する consent があるか<br>(dataset_id、purpose、有効期間)"}
  CON["POST /consents<br>同意 (consent) の JSON"] --> CHK
  CHK -->|"allow"| ING["/platform/ingest<br>に記録"]
  CHK -->|"allow / deny"| AUD["/audit/logs<br>に記録"]
  ING -.->|"Phase 3:<br>run_phase3_from_ingest.py"| AST["assistant (:8090)<br>plan / execute"]
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  class ING allow
```

publisher の入口は、MQTT と HTTP (`/simulate/publish`) の 2 つです。どちらから入ったデータも、同じ consent の判定を通ります。MQTT から入ったデータには `purpose` が無いため、publisher の既定値 (`research`) を使います。許可 (`allow`) と拒否 (`deny`) は、どちらも `/audit/logs` に残ります。

## 最短ルート

最初は次の 5 手順で十分です。

1. `PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ha-demo up --build -d`
2. `http://localhost:8123` を開き、`MQTT` integration を追加する
3. 同意 (consent) の JSON を登録する (Consent VC に相当)
4. `Developer Tools -> Actions` から `script.iw3ip_publish_demo_temperature` または `script.iw3ip_publish_demo_possible_littering` を実行する
5. `curl http://localhost:8080/platform/ingest` で共有結果を見る

分岐:

- Phase 1 だけ確認したい場合: `temperature` と `power` を送って `platform/ingest` を見る
- Phase 2 まで進む場合: `possible_littering` を送って `allow` と `deny` の両方を見る
- Phase 3 まで進む場合: `ha-demo-phase3` を起動して `run_phase3_from_ingest.py --plan-only` を実行する

## このページで分かること

- 実機がなくても `temperature`、`power`、`person_detected`、`flood_risk_high`、`possible_littering` を再現できること
- Home Assistant から MQTT へ流したデータを、IW3IP publisher がどう受け取り、正規化し、記録するか
- Phase 1 の状態共有と Phase 2 のイベント共有の違い
- 登録した同意 (consent) によって `allowed` / `denied` がどう変わるか
- `/platform/ingest` に蓄積したイベントを Phase 3 の `assistant` へ渡す方法

## よくある問題

- Home Assistant を起動しただけでは MQTT publish は動かず、最初に `MQTT` integration の追加が必要です
- 同意 (consent) の JSON を登録していないと、スクリプトを実行しても期待した共有結果になりません
- Home Assistant 側でイベントを送れていても、`purpose` が合わなければ publisher 側で拒否されます
- 実機がないぶん流れが見えにくいため、`/platform/ingest` と `/audit/logs` を都度確認してください
- Phase 3 では publisher と assistant を別サービスとして扱う必要があり、`share` と `execute` を混同しやすい点に注意してください

## 必要な環境

- Docker / Docker Compose が使える
- ブラウザで `http://localhost:8123` を開ける
- `curl` が使える
- [最短起動 (スタックを動かす)](../setup/quickstart.md) で起動した IPFS が動いたままの場合は、教材リポジトリで先に `cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down` を実行して止めておく (IPFS と publisher がどちらもポート 8080 を使うため)

この Hands-on は、ソースコードリポジトリ `Blockchain_IoT_Marketplace` の `main` ブランチを使います。

対応する主なファイル:

- [README（英語）](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/README.md)
- [README（日本語）](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/README_ja.md)
- [examples/ha_demo/README.md](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/README.md)
- [configuration.yaml](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/home-assistant-demo/config/configuration.yaml)
- [scripts.yaml](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/home-assistant-demo/config/scripts.yaml)
- [run_phase3_from_ingest.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/run_phase3_from_ingest.py)

## Phase 1: 状態共有を確認する

Phase 1 では、Home Assistant から publisher までの基本経路が正しく動いていることを確かめます。最初に状態データを 1 つ送り、`platform/ingest` に記録されることを確認すれば十分です。

### 1. 起動

シミュレーション環境を起動します。`PLATFORM_INGEST_READ_ENABLED=true` は、蓄積されたデータを確認するための `GET /platform/ingest` を有効にする指定です。この API は認証なしで全件を返すデモ用の機能で、指定しない場合は無効 (404) です。Part 2 以降では、読み出しに VC を提示して得るトークンを使います。

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ha-demo up --build -d
```

!!! note "初回の起動には時間がかかります"
    初回の `up --build` では、Home Assistant のイメージ (約 2.4 GB) をダウンロードするため、回線によっては 10 分ほどかかります。2 回目以降はダウンロードされたイメージを使うので、すぐに起動します。

!!! note "監査ログと consent は、ページをまたいで残ります"
    監査ログ (`/data/audit.db`) と登録した consent (`/data/consents.json`) は、Docker のボリューム `infra_publisher_data` に保存されます。`docker compose ... down` でコンテナを止めても消えないため、先に別のページを済ませている場合は、そのページで送ったイベントの監査ログや、登録した consent が一覧に混ざって表示されます。

Node-RED も一緒に使う場合:

```bash
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ha-demo --profile nodered up --build -d
```

確認:

```bash
curl http://localhost:8080/health
```

期待結果:

```json
{"status":"ok","service":"publisher"}
```

### 2. Home Assistant の初期設定

ブラウザで次を開きます。

- `http://localhost:8123`

初回はローカルユーザを作成します。ログイン後、Overview が表示されることを確認してください。

実画面例:

![Home Assistant overview](../assets/screenshots/ha-dashboard-overview.png)

確認ポイント:

- 左下に `Settings` が見えていること
- 中央に `Overview` が表示されていること
- ログイン後の通常画面まで到達していること

その後、`Settings -> Devices & Services -> Integrations` で `MQTT` integration を追加してください。

設定値:

- Host: `mosquitto`
- Port: `1883`

ここでの目的は、Home Assistant の script から `mqtt.publish` を使える状態にすることです。追加後は `MQTT` の詳細画面で `mosquitto` が見えていれば、この Hands-on の前提は満たせています。

実画面例:

![Home Assistant MQTT integration](../assets/screenshots/ha-mqtt-integration.png)

確認ポイント:

- `MQTT` という integration 名が見えていること
- `mosquitto` サービスが表示されていること
- この画面が見えれば `mqtt.publish` を使う準備は完了していること

### 3. 同意 (consent) の JSON を登録する (Consent VC に相当)

Home Assistant demo で扱うデータセットに対応する同意 (consent) を、JSON で `/consents` に登録します。内容は Consent VC に相当しますが、ここでは VC の署名は検証しません。ウォレットで VC を受け取って提示するのは、Part 2 の [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) からです。

```bash
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_temperature.json
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_power.json
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_person_detected.json
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_flood_risk_high.json
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_possible_littering.json
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_suspicious_activity.json
```

期待結果:

- 各レスポンスに `"status":"stored"` が含まれる

対象ファイル:

- [consent_temperature.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_temperature.json)
- [consent_power.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_power.json)
- [consent_person_detected.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_person_detected.json)
- [consent_flood_risk_high.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_flood_risk_high.json)
- [consent_possible_littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_possible_littering.json)
- [consent_suspicious_activity.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/consent_suspicious_activity.json)

### 4. Home Assistant から demo データを送る

Home Assistant の `Developer Tools -> Actions` から、次の script を実行します。画面上部の action 選択欄で `script.turn_on` を選び、target entity に対象の script を指定すると再現しやすいです。

実画面例:

![Home Assistant Developer Tools Actions](../assets/screenshots/ha-developer-tools-actions.png)

確認ポイント:

- 上部タブで `Actions` が選ばれていること
- action 選択欄で `script.turn_on` を使えること
- 右下の実行ボタンから対象 script を呼び出せること

- `script.iw3ip_publish_demo_temperature`
- `script.iw3ip_publish_demo_power`
- `script.iw3ip_publish_demo_person_detected`
- `script.iw3ip_publish_demo_flood_risk_high`
- `script.iw3ip_publish_demo_possible_littering`
- `script.iw3ip_publish_demo_suspicious_activity`
- `script.iw3ip_publish_demo_phase3_safety_scenario`

これらの script は、`scripts.yaml` に定義された `mqtt.publish` を呼び出します。

Phase の対応:

- Phase 1: 状態 (`homeassistant/state/...`)
  - `temperature`
  - `power`
- Phase 2: イベント (`homeassistant/event/...`)
  - `person_detected`
  - `flood_risk_high`
  - `possible_littering`
  - `suspicious_activity`

### 5. publisher 側の結果を確認

Home Assistant 側で script を実行したら、publisher 側で結果を確認します。

```bash
curl http://localhost:8080/platform/ingest
curl 'http://localhost:8080/audit/logs?limit=10'
```

確認ポイント:

- `platform/ingest` に送信済みデータが増える
- `audit/logs` に `allow` が残る
- `dataset_id`, `purpose`, `message_hash`, `raw_topic` が確認できる

監査ログからは、データを送れたかどうかに加えて、どの条件で送られたかも読み取ってください。

出力例:

![Publisher outputs](../assets/ha-demo-publisher-output.svg)

特に見る点:

- `/platform/ingest` に `home/event/possible_littering` と `home/event/suspicious_activity` が入っていること
- `/audit/logs` で `action: allow` と `raw_topic` が対応していること

ここまでで、登録した consent に一致するイベントが共有されることを確認しました。次のワークでは、consent の有効期限が切れたときにどうなるかを確かめます。

### ワーク: consent の有効期限が切れると拒否される

このワークは任意です。1.1 を終えるには、手順 5 までで十分です。

配布している `examples/ha_demo/consent_*.json` の `valid_to` は `2030-12-31T23:59:59Z` なので、そのままでは期限切れは起きません。ここでは `possible_littering` の consent をわざと期限切れにして登録し、拒否が起きることを確かめてから直します。VC の有効期間 (`valid_from` 〜 `valid_to`) の働きを確認できます。

#### Step 1. 期限切れの consent を登録する

`valid_to` を過去の日付に書き換えた内容を、そのまま `/consents` に送ります。ファイルは書き換えません。consent は `vc_id` ごとに上書きされるので、手順3で登録したものが置き換わります。

```bash
sed 's/"valid_to": "2030-12-31T23:59:59Z"/"valid_to": "2026-05-01T00:00:00Z"/' examples/ha_demo/consent_possible_littering.json \
  | curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @-
```

レスポンスが `"status":"stored"` で、`valid_to` が `2026-05-01T00:00:00Z` になっていることを確認します。

[検知イベントだけを共有する](webcam-event-sharing.md) や [ローカル VLM でカメラデータを意味づけ](local-vlm-distribution.md)、段階アクセスのページ ([信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md) など) を先に済ませている場合は、同じ `possible_littering` に有効な consent (`consent-littering-001`、`local-vlm-distribution-consent-webcam-001`、[蓄積した VLM の説明文を自然言語で検索する](vlm-caption-search.md) の `vlm-caption-search-consent-webcam-001` のいずれか) が残っていて、拒否が起きません。`curl http://localhost:8080/consents` で確かめ、残っていれば次のコマンドで削除します。このワークのあとで使う場合は、削除した consent を登録し直します (`curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/consent_possible_littering.json`、ローカル VLM の consent は `-d @examples/hands_on/local_vlm_distribution/fixtures/consent_webcam.json`、VLM 説明文検索の consent は `-d @examples/hands_on/vlm_caption_search/fixtures/consent_caption_search.json`)。

```bash
curl -X DELETE http://localhost:8080/consents/consent-littering-001
curl -X DELETE http://localhost:8080/consents/local-vlm-distribution-consent-webcam-001
curl -X DELETE http://localhost:8080/consents/vlm-caption-search-consent-webcam-001
```

続けて、手順4の `script.iw3ip_publish_demo_possible_littering` と `script.iw3ip_publish_demo_suspicious_activity` を実行します。

#### Step 2. 監査ログで「拒否」を確認する

audit ログを読みます。zsh では `?` がワイルドカード扱いになるため、URL をクォートで囲みます。

```bash
curl 'http://localhost:8080/audit/logs?limit=20'
```

`action` / `dataset_id` / `reason` / `subject_did` に注目してください。

??? question "何が読み取れればよい?"
    - `possible_littering` は `action: "deny"`、`reason: "no_matching_consent"`、`subject_did: "unknown"` になっています。
    - `suspicious_activity` は `action: "allow"`、`reason: "sent"` で、`subject_did` に、一致した consent のデータ主体の DID (`did:example:ha-demo-operator`) が入っています。
    - consent は登録されているのに、一致するものが見つからない状態です。

#### Step 3. 原因を確かめる

登録されている consent を一覧で見て、`possible_littering` と `suspicious_activity` の `valid_from` と `valid_to` を比べます。

```bash
curl http://localhost:8080/consents
```

??? tip "ヒント"
    `valid_from` 〜 `valid_to` が VC の有効期間です。**今日の日付がこの範囲の外**だと、その consent は一致しません。

#### Step 4. 直して登録し直す

元のファイル (`valid_to` が 2030 年) を登録し直し、`"status":"stored"` が返ることを確認します。

```bash
curl -X POST http://localhost:8080/consents -H 'Content-Type: application/json' -d @examples/ha_demo/consent_possible_littering.json
```

#### Step 5. もう一度イベントを送って確認する

`script.iw3ip_publish_demo_possible_littering` をもう一度実行し、`/platform/ingest` に今度は入ることを確認します。

```bash
curl 'http://localhost:8080/platform/ingest'
```

??? note "うまくいかないとき"
    - 既存の `deny` ログは履歴として残ります。必ず **consent を登録し直したあとに送った新しいイベント** で確認してください。
    - それでも拒否される場合は、`purpose` が consent の `allowed_purposes` に含まれているかも確認します。
    - 詳しくは [トラブルシュート](../operations/troubleshooting.md) の「`no_matching_consent`」の項目を参照してください。

#### 考えてみよう

VC になぜ有効期限があるのでしょうか。期限の無い同意と比べて何が安全になるのか、また実運用で期限が切れたときにどう運用すべきかを考えてみてください。

Home Assistant → publisher の基本共有経路が動いていることを確認できました。次は purpose の不一致による拒否を確認します。

## Phase 2: イベント共有と拒否を確認する

この節は任意です。最短ルートでは Phase 1 までで十分です。

### 6. 拒否ケースを確認

Home Assistant script では主に許可されるケースを流すので、拒否ケースは HTTP 疑似投入で確認します。

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/flood_risk_high",
    "payload":{
      "event_type":"flood_risk_high",
      "data":{"zone":"river-west","severity":"high"},
      "ts":"2026-03-10T10:05:00Z",
      "source":"home_assistant_demo"
    },
    "purpose":"advertising"
  }'
```

期待結果:

```json
{"status":"denied","dataset_id":"home/event/flood_risk_high","reason":"no_matching_consent"}
```

「イベントを作れたこと」と「共有が許可されること」は別だと分かります。

流れの見方:

![Denied flow](../assets/ha-demo-denied-flow.svg)

ここで見る点:

- 入力 topic は正しくても、`purpose` が登録した consent と一致しないと拒否されること
- `simulate/publish` のレスポンスと `audit/logs` の両方で拒否を確認すること

### 7. MQTT 経路を直接試す

この手順も任意です。

Home Assistant を使わず、同じ topic に直接 publish することもできます。

```bash
docker exec -i iw3ip-mosquitto mosquitto_pub \
  -h localhost -p 1883 \
  -t homeassistant/event/possible_littering \
  -m "$(cat examples/ha_demo/payload_possible_littering.json)"
```

関連ファイル:

- [payload_temperature.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/payload_temperature.json)
- [payload_power.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/payload_power.json)
- [payload_person_detected.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/payload_person_detected.json)
- [payload_flood_risk_high.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/payload_flood_risk_high.json)
- [payload_possible_littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/payload_possible_littering.json)

MQTT から入ったデータには `purpose` が無いため、publisher の既定値 (`research`) で判定されます。手順3で登録した `possible_littering` の consent は `research` を許可しているので、このイベントは許可 (`allow`) され、`audit/logs` には `reason: "sent"` の行が増えます。同じ MQTT 経路でも、一致する consent が無ければ、ワーク (consent の有効期限切れ) で見たように拒否 (`deny`) されます。共有されるかどうかを決めるのは経路ではなく consent です。Phase 3 では、共有されたイベントを assistant へ渡し、要求理解と実行を確認します。

## Phase 3: assistant の plan と execute を確認する

この節は任意です。Phase 3 は [地域安全アシスタントを動かす](regional-safety-assistant.md) (Part 3) でも扱います。この節では Python 3 を使います。

### 8. Phase 3 を試す

Phase 3 では、publisher に入ったイベントを `assistant` の `observed_events` へ変換して、`plan -> execute` を確認します。

起動:

```bash
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ha-demo-phase3 up --build -d
```

その後、Home Assistant で次の script を実行します。

- `script.iw3ip_publish_demo_phase3_safety_scenario`

この script は、`park-north` に対して次のイベントを連続投入します。

- `possible_littering` を 3 回
- `suspicious_activity` を 1 回

次に、まず `plan` を確認します。

```bash
python3 examples/ha_demo/run_phase3_from_ingest.py \
  --plan-only \
  --request-file examples/ha_demo/phase3_request_park_safety.json
```

この段階で確認する項目:

- `status` が `planned`
- `plan.watch_events` に `possible_littering` と `suspicious_activity` が入る
- `plan.actions` に `light_on` と `send_notification` が入る

出力例:

```json
{
  "status": "planned",
  "plan": {
    "target_area": "park-north",
    "watch_events": ["possible_littering", "suspicious_activity"],
    "actions": [
      {"action_type": "light_on", "target": "park-north-light-1"},
      {"action_type": "send_notification", "target": "park-north-manager"}
    ]
  }
}
```

その後、publisher に蓄積されたイベントを assistant へ渡して `execute` を確認します。

```bash
python3 examples/ha_demo/run_phase3_from_ingest.py \
  --request-file examples/ha_demo/phase3_request_park_safety.json
```

期待結果:

- `execution.evaluation.triggered` が `true`
- `actions_executed` に `light_on` と `send_notification` が含まれる

「要求 → plan」と「観測イベント → execute」が分離していることを確認できます。

出力例:

![Plan and execute outputs](../assets/ha-demo-plan-execute.svg)

`execute` で特に見る点:

- `evaluation.triggered` が `true`
- `matched_counts.possible_littering` が 3 以上
- `matched_counts.suspicious_activity` が 1 以上
- `actions_executed` に 2 件の action が入る

`/platform/ingest` はそれまでの手順で送ったイベントも保持しているため、手順4やワークで送った `park-north` のイベントが時間窓内に残っていると、その分も数えられます。ちょうど 3 と 1 で確かめたい場合は、script を実行する前に `docker compose -f infra/docker-compose.yml restart publisher` で publisher を再起動してください (蓄積はメモリ上にあるため消えます。登録した consent は残ります)。

## 補足

### 9. Node-RED を使う場合

Node-RED を使うと、時刻条件や手動ボタンで疑似イベントを流しやすくなります。

インポート用 flow:

- [nodered_flows.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ha_demo/nodered_flows.json)

Node-RED は必須ではありません。まず Home Assistant demo だけで全体の流れを確認し、イベント注入を柔軟にしたい場合に追加してください。

### 10. 何が Phase 1 で、何が Phase 2 / 3 なのか

このサンプルは 1 つの環境で Phase 1 / Phase 2 / Phase 3 を通して確認できます。

- Phase 1:
  - `temperature` や `power` のような状態共有
  - 基本的な受信、正規化、送信、記録
- Phase 2:
  - `flood_risk_high` や `possible_littering` のようなイベント共有
  - `purpose` と登録した consent に基づく条件付き共有
- Phase 3:
  - publisher にたまったイベントを assistant に渡して `execute` する
  - `triggered` と `actions_executed` を確認する

学習順の次のページは [次に進む](#次に進む) を参照してください。

### 11. 停止

Node-RED や Phase 3 を起動したかどうかに関係なく、次の 1 行でまとめて止められます。

```bash
docker compose -f infra/docker-compose.yml --profile ha-demo --profile ha-demo-phase3 --profile nodered down
```

続けて [最短起動 (スタックを動かす)](../setup/quickstart.md) に進む場合は、ここで publisher を止めてください。最短起動で起動する IPFS と publisher は、どちらもポート 8080 を使います。

## 将来の発展

このサンプルでは IW3IP の基本経路を扱いました。将来的には、次のような外部環境との接続が考えられます。

### FIWARE

都市・施設・複数組織にまたがる IoT データを `Context Broker` と `IoT Agent` で扱う基盤です [1]。Home Assistant より構成は大きくなりますが、複数主体のデータ連携や通知購読を含む研究拡張に向いています。構成要素の使い方は公式のチュートリアル [2] で順に試せます。

### Eclipse Ditto

機器状態やコマンドをデジタルツインとして扱う基盤です [3]。Phase 3 と組み合わせると、共有イベント → 判断 → 状態更新・制御結果まで追跡できます。MQTT で機器とつなぐ方法は [4] にまとめられています。

### CARLA

都市空間・車両・歩行者・仮想センサを含むシミュレータです [5]。導入の手間はかかりますが、地域安全・防災・交通系のイベント生成に使え、Phase 2 / 3 の評価環境として利用できます。使い方はドキュメント [6] にまとめられています。

## 次に進む

次は [最短起動 (スタックを動かす)](../setup/quickstart.md) です。そのあと Part 1 の 1.2 に進み、[ハンズオン](index.md#12-デバイスからデータを取る) の 1.2 にある 3 ページから、手元の機材に合わせて 1 つを選びます。

- [AI カメラで人物を検知する (HUSKYLENS2)](huskylens2.md) と [USB カメラでポイ捨てを検知する (OpenCV)](webcam.md) は、最短起動のスタックを使います。先に [11. 停止](#11-停止) のコマンドで publisher を止めてから、最短起動に進みます。
- 1.2 で HA SSI Publisher を選ぶ場合は、最短起動の前に、直接 [Home Assistant のデータを取り込む (HA SSI Publisher)](ha-ssi-publisher.md) に進みます。このページと同じ publisher を使います。[11. 停止](#11-停止) で止めてから、そのページの手順 1 で起動し直します。最短起動は、そのページを終えてから 1.3 の前に行います。

このページの Phase 2・3 は、コースの後半で次のページでも扱います。今は先に進む必要はありません。

- [防災イベントを共有する](environment-disaster.md) (Part 2 の 2.1)
- [地域安全アシスタントを動かす](regional-safety-assistant.md) (Part 3)

ここで終える場合は、[11. 停止](#11-停止) のコマンドで止めておきます。

## 参考文献

[1] FIWARE Foundation, "FIWARE," <https://fiware.org/>

[2] FIWARE Foundation, "NGSI-v2 Smart Supermarket Tutorials," <https://fiware-tutorials.readthedocs.io/en/latest/>

[3] Eclipse Foundation, "Eclipse Ditto," <https://eclipse.dev/ditto/>

[4] Eclipse Foundation, "Eclipse Ditto Documentation: MQTT 3.1.1 protocol binding," <https://eclipse.dev/ditto/connectivity-protocol-bindings-mqtt.html>

[5] CARLA Team, "CARLA Simulator," <https://carla.org/>

[6] CARLA Team, "CARLA Simulator Documentation," <https://carla.readthedocs.io/>
