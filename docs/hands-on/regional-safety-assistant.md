# 地域安全アシスタントを動かす

Phase 2 で共有するようなイベント (`possible_littering` など) を収めたサンプルファイルを材料に、人の自由文の要求を planner が plan に分解して応答する、Phase 3 の基本になるサンプルです。このページの planner は、キーワードで判断する rule-based のもので、次の [AI に手順を考えさせる (LLM Planner)](llm-planner.md) で LLM に差し替えます。

> **やること**: 自由文の要求 → plan → execute の流れを通す
>
> **前提**: 2.1 のどちらか 1 ページ ([検知イベントだけを共有する](webcam-event-sharing.md) か [防災イベントを共有する](environment-disaster.md))。このページはサンプルのイベントファイル (`possible_littering` など) を使うので、前者を読んでいると分かりやすいです
>
> **起動しておくもの**: なし。§1 で assistant を起動します
>
> **使うもの**: PC のみ
>
> **所要時間**: 約 60 分

!!! note "このページの位置付け"
    - Part 3 の 3.4 です ([ハンズオン](index.md#34-地域安全アシスタント))。
    - このページの「Phase 2」「Phase 3」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: [蓄積した VLM の説明文を自然言語で検索する](vlm-caption-search.md)
    - 次のページ: [AI に手順を考えさせる (LLM Planner)](llm-planner.md)

[検知イベントだけを共有する](webcam-event-sharing.md) の発展として、**人間の要求を planner が解釈し、イベント収集・条件判定・機器操作へ分解する** 流れを確認します。

Phase 2 では `possible_littering` のようなイベントを共有しました。  
Phase 3 では、その先として、次の流れを扱います。

`人間の要求 -> planner -> 実行計画 -> イベント評価 -> 機器操作`

## 最短ルート

最初は次の 4 手順で十分です。

1. `assistant` サービスを起動する
2. `/assistant/plan` を呼んで `park-north` の plan を確認する
3. `/assistant/execute` を呼んで `triggered: true` を確認する
4. `/assistant/executions` を見て、要求・計画・実行結果が 1 つにつながっていることを確認する

その後の分岐:

- `plan` だけ見たい場合: `/assistant/plan` の確認まででよいです
- 実行まで確認したい場合: `execute` と `executions` まで続けます
- LLM まで広げたい場合: 次の [AI に手順を考えさせる (LLM Planner)](llm-planner.md) へ進みます

## このページで分かること

- Phase 2 のイベント共有が、Phase 3 でどのように判断と制御へ広がるか
- `plan` と `execute` を分ける理由
- planner、evaluator、actuator を分けて設計する意味

## つまずきやすい点

- `plan` が作れたことと、`execute` で条件成立したことは別
- イベント件数の評価と機器操作を 1 つの処理だと思うと流れが見えにくい
- このページでは問題用プログラムではなく、最小実装そのものを読むため、モジュール境界に注目する必要がある

## 必要な環境 { #前提 }

- Docker / Docker Compose が使える [1]
- `curl` が使える
- ソースコードリポジトリ `Blockchain_IoT_Marketplace` の `main` ブランチを使う

## 対応するソースコード

このハンズオンでは、次のファイルを使います。`assistant/app/main.py` は FastAPI [2] で作った API サーバーです。

- [assistant/app/main.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/assistant/app/main.py)
- [assistant/app/rule_based_planner.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/assistant/app/rule_based_planner.py)
- [assistant/app/planner_factory.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/assistant/app/planner_factory.py)
- [assistant/app/evaluator.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/assistant/app/evaluator.py)
- [assistant/app/actuator.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/assistant/app/actuator.py)
- [examples/phase3_request_park_safety.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/phase3_request_park_safety.json)
- [examples/phase3_events_park_safety.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/phase3_events_park_safety.json)

このページでは `問題用プログラム / 解答用プログラム` ではなく、**最小実装そのもの**を読む形にしています。  
理由は、planner・evaluator・actuator のモジュール境界自体が学習対象だからです。

## 想定シナリオ

利用者は次のように依頼します。

> 公園北側でポイ捨てや危険行動が増えていたら教えて。必要なら照明をつけて管理者に通知して。

この要求を、assistant は次のように解釈します。

1. 対象場所は `park-north`
2. 注目するイベントは `possible_littering` と `suspicious_activity`
3. しきい値を超えたら `light_on` と `send_notification` を実行する

## シーケンス図

```mermaid
sequenceDiagram
  participant User as 利用者
  participant API as Assistant API
  participant Planner as Planner
  participant Evaluator as Evaluator
  participant Actuator as Actuator
  participant Log as Execution Store

  User->>API: POST /assistant/plan
  API->>Planner: request_text を渡す
  Planner-->>API: 実行計画を返す
  API-->>User: plan

  User->>API: POST /assistant/execute
  API->>Planner: request_text を計画へ変換
  Planner-->>API: plan
  API->>Evaluator: plan と observed_events を渡す
  Evaluator-->>API: triggered / reason
  alt triggered == true
    API->>Actuator: actions を実行
    Actuator-->>API: executed actions
  end
  API->>Log: 実行履歴を保存
  API-->>User: execution result
```

`plan` と `execute` が分かれている点と、`execute` では要求に `observed_events` が無ければサンプルイベントファイルを読み込んで評価する点に注目してください。

## Phase 3: planner が要求をどう解釈するかを見る

### 1. assistant サービスを起動

`Blockchain_IoT_Marketplace` リポジトリで次を実行します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile assistant up --build -d assistant
```

確認:

```bash
curl http://localhost:8090/health
```

期待結果:

```json
{"status":"ok","service":"assistant"}
```

もし `Connection refused` や `Recv failure: Connection reset by peer` が出る場合:

- コンテナ起動に時間がかかっている可能性があります。起動した直後は、どちらかが出ることがあります。数秒待ってから、もう一度実行します
- `docker ps` で `assistant` が `Up` か確認してください
- `docker compose -f infra/docker-compose.yml --profile assistant logs assistant` でログも確認できます

### 2. 計画生成を確認

まず、自然言語要求がどのような計画に変換されるかを見ます。

```bash
curl -X POST http://localhost:8090/assistant/plan \
  -H 'Content-Type: application/json' \
  -d @examples/phase3_request_park_safety.json
```

期待結果の例:

```json
{
  "status": "planned",
  "plan": {
    "intent": "monitor_public_safety",
    "target_area": "park-north",
    "watch_events": ["possible_littering", "suspicious_activity"],
    "actions": [
      {"action_type": "light_on", "target": "park-north-light-1", "parameters": {"brightness": 80}},
      {"action_type": "send_notification", "target": "park-north-manager", "parameters": {"channel": "mobile_push"}}
    ]
  }
}
```

確認ポイント:

- `target_area` が `park-north` になっている
- `watch_events` に `possible_littering` が入っている
- `actions` に `light_on` と `send_notification` が入っている

次に、その `plan` をもとにイベント評価と機器操作がどう進むかを見ます。

## Phase 3: evaluate と actuator がどう動くかを見る

### 3. 実行を確認

次に、サンプルイベントを使って実際に判定と制御を走らせます。

```bash
curl -X POST http://localhost:8090/assistant/execute \
  -H 'Content-Type: application/json' \
  -d @examples/phase3_request_park_safety.json
```

期待結果の例 (rule-based planner は「公園北側」「ポイ捨て」「照明」「通知」などの語を探して plan を作ります):

```json
{
  "status": "executed",
  "execution": {
    "request_text": "公園北側でポイ捨てや危険行動が増えていたら教えて。必要なら照明をつけて管理者に通知して。",
    "evaluation": {
      "triggered": true,
      "matched_counts": {"possible_littering": 3, "suspicious_activity": 0},
      "reason": "possible_littering=3 >= 3"
    },
    "actions_executed": [
      {"action_type": "light_on", "target": "park-north-light-1", "parameters": {"brightness": 80}},
      {"action_type": "send_notification", "target": "park-north-manager", "parameters": {"channel": "mobile_push"}}
    ]
  }
}
```

この結果は、サンプルイベントファイルに `possible_littering` が 3 件含まれているため、しきい値を満たしていることを意味します。

判定の見方:

- `possible_littering` の件数がしきい値以上
- 場所が `park-north`
- その結果 `triggered: true`
- そのため `light_on` と `send_notification` を実行

### 4. 実行履歴を確認

```bash
curl http://localhost:8090/assistant/executions
```

確認ポイント:

- 元の `request_text`
- 生成された `plan`
- 評価結果 `evaluation`
- 実行された `actions_executed`

が 1 つの履歴として残ります。この最小実装の actuator は、実行するはずの操作を記録して返すだけで、実際の照明や通知は動かしません。


## Phase 3: Phase 2 との違い

### 5. Phase 2 と Phase 3 の違い

Phase 2 では、主に次を扱いました。

- イベントを共有する
- Consent や policy で `allow` / `deny` を判定する

Phase 3 では、その上に次が追加されます。

- 人間の要求を解釈する
- 必要なイベントを選ぶ
- 判定条件をまとめる
- 条件成立時に機器操作を行う


### 6. 成功判定

このハンズオンでは、次を確認できれば成功です。

- `/assistant/plan` が自然言語要求を計画へ変換する
- `/assistant/execute` が `triggered: true` を返す
- `actions_executed` に `light_on` と `send_notification` が入る
- `/assistant/executions` で履歴を確認できる

### 7. よくある問題

#### `examples/phase3_request_park_safety.json` が見つからない

- 実行ディレクトリが `Blockchain_IoT_Marketplace` のルートか確認してください

#### 期待した action が実行されない

- `examples/phase3_events_park_safety.json` のイベント件数がしきい値未満の可能性があります
- `possible_littering` の件数と `location` を確認してください

#### どこが AI なのか分かりにくい

この最小実装では、planner はまだルールベースです。  
ただし、**自然言語要求を構造化計画へ変換するモジュール境界**を先に作っているため、将来的に LLM や外部 planner に差し替えやすくしています。

### 8. 停止

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile assistant stop assistant
```

## 次に進む

次は [AI に手順を考えさせる (LLM Planner)](llm-planner.md) です。このページの rule-based planner を、LLM を使う planner に差し替えます。

- 先に [8. 停止](#8-停止) のコマンドで assistant を止めます。次のページの段階 1 は、同じポート 8090 で assistant をホストの `uvicorn` で起動します。

関連するページ:

- Phase 2 からつなげて理解したい場合: [検知イベントだけを共有する](webcam-event-sharing.md)
- Phase 1 の基礎から見直したい場合: [Home Assistant のデータを取り込む (HA SSI Publisher)](ha-ssi-publisher.md)

## 参考文献

[1] Docker, "Get Docker," Docker Docs, <https://docs.docker.com/get-started/get-docker/>

[2] FastAPI, "FastAPI," <https://fastapi.tiangolo.com/>
