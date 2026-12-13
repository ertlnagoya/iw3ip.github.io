# LLM Planner 置き換え仕様

!!! abstract "このページの位置付け"
    [設計](../design/index.md) の章の設計仕様です。手順やコマンドではなく、仕組みと設計判断の理由を扱います。

[地域安全アシスタントを動かす](regional-safety-assistant.md) の planner を、LLM（Large Language Model、大規模言語モデル）ベースに置き換えるための仕様書です。  
実装手順は [AI に手順を考えさせる (LLM Planner)](llm-planner.md) で扱い、このページでは何を固定し、どこを差し替えるかを定義します。

## このページで分かること

- LLM planner に置き換えるときの設計境界
- 既存の evaluator / actuator / API をそのまま残す理由
- 許可リスト（allow list）、validator、fallback を先に決める理由

## つまずきやすい点

- 「LLM を入れる = 全体を AI 化する」と考えると設計が崩れやすい
- 仕様書の段階では、実装手順より先に責務分離を見る必要がある
- 出力を自由文にせず、構造化 JSON に制約する理由を見落としやすい

## 目的

現在の Phase 3 サンプルの planner (`rule_based_planner.py`) は、キーワードで場所・イベント・操作を決める rule-based 方式です。  
学習用としては分かりやすい一方、自然言語の表現ゆれに弱いという課題があります。

LLM planner では、LLM を使って次のようにしています。

- 言い回しが違う要求文からも、場所・イベント・操作を読み取る
- 出力は自由に生成させず、決められた JSON の形式に制約する
- 評価と制御は既存の `evaluator` / `actuator` を再利用する

## この仕様の前提

差し替える対象は `planner` だけです。以下はそのまま再利用します。

- `assistant/app/evaluator.py`
- `assistant/app/actuator.py`
- `assistant/app/models.py`
- `POST /assistant/plan`
- `POST /assistant/execute`

LLM は計画を担当し、制御の実行は担当しません。

## 設計方針

### 1. LLM の責務を限定する

LLM が担当するのは、次だけです。

- 要求文の意図を読む
- 対象場所を推定する
- 注目イベントを選ぶ
- しきい値候補を作る
- 実行候補アクションを選ぶ

次は LLM に任せません。

- 実際のイベント件数評価
- 最終的な trigger 判定
- 実際の機器操作
- 監査ログ保存

### 2. 出力を構造化 JSON に制約する

LLM の出力は既存の `ExecutionPlan` に近い構造へ制約します。自然文のままだと後段が不安定になるためです。

最小の出力例:

```json
{
  "intent": "monitor_public_safety",
  "target_area": "park-north",
  "time_window_minutes": 30,
  "watch_events": ["possible_littering", "suspicious_activity"],
  "thresholds": {
    "possible_littering": 3,
    "suspicious_activity": 1
  },
  "actions": [
    {
      "action_type": "light_on",
      "target": "park-north-light-1",
      "parameters": {"brightness": 80}
    },
    {
      "action_type": "send_notification",
      "target": "park-north-manager",
      "parameters": {"channel": "mobile_push"}
    }
  ]
}
```

## 入出力仕様

### 入力

- `request_text`
- 利用可能イベント一覧
- 利用可能アクション一覧
- 利用可能エリア一覧

### 出力

- `ExecutionPlan` に変換可能な JSON

### エラー時

LLM の出力が不正な場合は、そのまま使わず、次のどちらかで処理します。

1. rule-based planner へフォールバック
2. `plan_error` を返して再入力を促す

初期実装では、rule-based planner へフォールバックするほうが安全です。

## 許可リスト

LLM がイベント名やアクション名を自由に作ることは禁止し、必ず許可リストから選ばせます。

### 許可イベント

- `possible_littering`
- `suspicious_activity`
- `person_detected`

### 許可アクション

- `light_on`
- `send_notification`
- `show_warning`

### 許可エリア

- `park-north`
- `park-south`
- `station-front`
- `unknown-area`（場所を特定できないとき）

`target_area`、`watch_events`、`actions[].action_type` に LLM が許可外の値を返した場合は、planner 側で拒否します。`thresholds` のキーは検証しません。許可外のキーは、件数 0 として扱われます。

## 推奨アーキテクチャ

```mermaid
flowchart LR
  A["request_text"] --> B["LLM Planner Adapter"]
  B --> C["JSON Validator"]
  C --> D["ExecutionPlan"]
  D --> E["Evaluator"]
  E --> F["Actuator"]
  C --> G["Fallback Rule-based Planner"]
```

LLM の呼び出しは本体に直接書かず、adapter、validator、fallback の 3 つに分けます。

## 実装済みのモジュール

`assistant/app/` に次のファイルがあります。

- `assistant/app/planner_interface.py`
- `assistant/app/rule_based_planner.py`
- `assistant/app/llm_planner.py`
- `assistant/app/llm_provider.py`
- `assistant/app/llm_prompt.py`
- `assistant/app/plan_validator.py`
- `assistant/app/planner_factory.py`

役割:

- `planner_interface.py`
  - planner の共通インターフェース (`plan()` と診断情報の取得)
- `rule_based_planner.py`
  - キーワードで plan を作る rule-based planner (fallback にも使う)
- `llm_planner.py`
  - LLM で plan を作り、失敗したら fallback する
- `llm_provider.py`
  - LLM の呼び出し (stub と OpenAI 互換 API)
- `llm_prompt.py`
  - system prompt と user prompt の組み立て
- `plan_validator.py`
  - 許可リストとの照合 (pydantic での形式の検証は `llm_planner.py` の `ExecutionPlan.model_validate` で行う)
- `planner_factory.py`
  - `rule_based` / `llm` の切り替え

## プロンプト設計の要件

LLM には少なくとも次を与えます。

- あなたは地域安全 assistant の planner である
- 出力は JSON のみ
- 許可イベントと許可アクション以外は出力しない
- 不明なら `unknown-area` を返す
- しきい値は整数で返す

悪い例:

- 長い説明文を返す
- 新しいイベント名を勝手に作る
- 実行結果を推測して返す

良い例:

- 既存 schema に一致する最小 JSON を返す

## 検証項目

### 構造検証

- JSON として parse できる
- 必須キーがある
- 型が正しい

### 制約検証

- `watch_events` が許可イベントのみ
- `actions[].action_type` が許可アクションのみ
- `target_area` が許可エリアか `unknown-area`

### 実用検証

- 同じ要求に対して大きくぶれない
- 日本語と英語の両方で最低限動く
- 曖昧な要求でも危険な action を勝手に追加しない

## 評価観点

演習では、次の点を確認します。

1. rule-based planner と LLM planner の違いを説明できる
2. LLM が表現ゆれに強い点と、許可外の値を返すことがある危うさの両方を説明できる
3. validator と fallback がなぜ必要か説明できる
4. 「LLM に全部任せない」設計理由を説明できる

## 非目標

この段階では、次はまだ扱いません。

- 複数ターン対話
- 長期記憶
- 自律的な再計画
- 任意の機器を自由操作する agent

この段階では、自然言語を既存の plan schema に変換することだけを対象にします。

## 実装の順序

1. `Planner` インターフェースを固定する
2. `LLMPlanner` を追加する
3. JSON validator を追加する
4. フォールバックを追加する
5. 環境変数 `ASSISTANT_PLANNER_MODE=rule_based|llm` で切り替える
6. pytest で JSON 検証とフォールバックを確認する

## このページで学べること

- LLM を、出力に制約を付けたコンポーネントとして扱える
- AI を入れるときに、どこを決定的な処理として残すべきか理解できる
- LLM を足すときも、計画だけを任せ、評価と操作は従来の部品に残す、という段階的な拡張のしかたを学べる
