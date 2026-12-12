# 機器間での連携認証 (Service VC / Stage 4 prep)

人ではなく、サービス (プログラム) が VC を持って継続的に書き込む M2M (machine to machine) のケースを扱います。

> **やること**: ServiceVC を持つサービスから連続書き込みを認可する
>
> **前提**: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) と [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md)
>
> **起動しておくもの**: 2.2・2.3 で起動した publisher (`ssi-wallet` プロファイル)。止めた場合は手順 1 で起動します。最短起動の IPFS は止めておきます (ポート 8080 が重なるため)
>
> **使うもの**: PC + スマホ (iw3ip-wallet)
>
> **所要時間**: 約 45 分

!!! note "このページの位置付け"
    - Part 2 の 2.3 の 2 ページ目です ([ハンズオン](index.md#23-役割の分離--閲覧と書き込みを分ける))。
    - Stage 1 (ConsentVC + PolicyToken) と Stage 3 (ViewerVC + ViewerToken) を済ませた前提で進めます。本ページは「**人ではないサービス**が VC を持って継続的に書き込む」M2M ケースを扱います。
    - 「Stage 4 prep」は、Stage 4 の準備という意味です。Stage 4 は、LLM Planner が plan の各ステップを実行するときの認可を VC で証明する段階として計画されています。このページの ServiceVC はその準備にあたります (詳しくは [このハンズオンの限界 (将来課題)](#このハンズオンの限界-将来課題))。
    - 前のページ: [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md) (2.3)
    - 次のページ: [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) (2.4)

!!! tip "dataset の選択"
    例は `home/env/temperature` ですが、Stage 0 と同じ
    `home/event/possible_littering` でも同じ手順で通ります
    ([service-possible-littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/service-possible-littering.json)
    が登録済)。

## 目的

ConsentVC の PolicyToken は **5 分有効で、1 回だけ使える** もので、人間が 1 件ずつ
同意する使い方を想定しています。一方で **MQTT で毎秒イベントを取り込むサービス**には、
毎回提示が要求される PolicyToken は適しません。

ServiceVC は「**サービスが継続的に書き込んでよい**」ことを表す M2M VC
で、提示すると、1 時間有効で TTL 内は何度でも使える ServiceToken が発行されます。
publisher プロセスがこの ServiceToken を保持し、各 MQTT メッセージに
Bearer ヘッダで添えて `/platform/ingest` を呼び出す想定です。

```mermaid
sequenceDiagram
  participant S as サービス
  participant V as Verifier
  participant P as Publisher
  S->>V: ServiceVC 提示 (1 回)
  V-->>S: ServiceToken (1h, 複数回)
  S->>P: POST /platform/ingest x N
  Note over P: 認可は ServiceToken で
```

## このページで分かること

- 「人の VC (ConsentVC)」と「サービスの VC (ServiceVC)」を分ける理由
- 1 回だけの書き込み、複数回の読み出し、複数回の書き込みという、
  トークンの 3 通りの使われ方
- ServiceToken の TTL 1 時間・write_count 増加の振る舞い
- `/platform/ingest` が PolicyToken と ServiceToken の両方を受け付ける
  仕組み (順序: まず PolicyToken として探し、登録されていなければ ServiceToken として探す)

次の図は、`/platform/ingest` が Bearer トークンを確かめる順序です。

```mermaid
flowchart TB
  REQ["POST /platform/ingest<br>Authorization: Bearer トークン"]
  Q1{"PolicyToken として<br>登録されているか"}
  QP{"期限内、未使用、<br>dataset_id が一致するか"}
  OKP["受け付ける<br>トークンは使用済みになる"]
  Q2{"ServiceToken として<br>登録されているか"}
  QS{"期限内 (1 時間)、<br>dataset_id が一致するか"}
  OKS["受け付ける<br>write_count を 1 増やす"]
  NGP["拒否<br>policy_token_...<br>(未知のトークンもここ)"]
  NGS["拒否<br>service_token_expired など"]
  REQ --> Q1
  Q1 -->|"はい"| QP
  QP -->|"はい"| OKP
  QP -->|"いいえ"| NGP
  Q1 -->|"いいえ"| Q2
  Q2 -->|"はい"| QS
  Q2 -->|"いいえ"| NGP
  QS -->|"はい"| OKS
  QS -->|"いいえ"| NGS
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class OKP,OKS allow
  class NGP,NGS deny
```

受け付けた場合も拒否した場合も、監査ログに 1 行が残ります。PolicyToken は 1 回使うと使用済みになりますが、ServiceToken は期限内なら何度でも通り、そのたびに `write_count` が増えます。

## 必要な環境

- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) を通している
- publisher が `main` ブランチのコードで起動している
- スマホで iw3ip-wallet が使える (§2・§3 で ServiceVC の受け取りと提示に使います)
- コマンド中の `$HOST_IP` と URL 中の `<HOST_IP>` は、PC の LAN IP を表します。使うターミナルごとに、最初に `export HOST_IP='<PC の LAN IP>'` を実行してください (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。ブラウザやスマホに入力する URL の `<HOST_IP>` は、同じ IP に置き換えます

## 1. 起動とメタデータ確認

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet up --build -d

# ServiceVC が含まれていることを確認。現在のリリースでは ConsentVC /
# ViewerVC / ServiceVC / DataUserVC / SellerVC / PurchaseViewerVC の 6 種類。
# PurchaseViewerVC には Tier 別の .full / .access / .event もあり、項目は計 9 個並ぶ
curl -s http://$HOST_IP:8080/.well-known/openid-credential-issuer | python3 -m json.tool | grep -A2 ServiceVC
```

`"vct": "https://iw3ip.example/credentials/ServiceVC/v1"` が表示されれば成功です。

`up --build` の直後は publisher がまだ起動しきっておらず、`curl` が `Connection reset by peer` や `Empty reply from server` で失敗したり、`python3 -m json.tool` が `Expecting value` で止まったりすることがあります。その場合は数秒待ってから `curl http://$HOST_IP:8080/health` を実行し、`{"status":"ok","service":"publisher"}` が返ってから、上の確認をもう一度実行します。

## 2. ServiceVC を発行 (人手の代用 = 実機 wallet)

実運用では publisher 内蔵 holder に発行しますが、ハンズオンとしては
スマホ wallet を使うのが簡単です。PC ブラウザで:

```
http://<HOST_IP>:8080/issuer/offer?type=ServiceVC&dataset_id=home/env/temperature&purpose=write_continuous
```

表示された QR (または deeplink) をスマホ wallet で開き、受領します。

claim:

- `dataset_id`: `home/env/temperature`
- `allowed_actions`: `["write_continuous"]`

## 3. ServiceVC を提示

```
http://<HOST_IP>:8080/verifier/request?dataset_id=home/env/temperature&vc_kind=ServiceVC
```

`vc_kind=ServiceVC` は必須です (指定しないと ConsentVC 用の Presentation Definition が選ばれます)。

提示したら、publisher のログを確かめます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep service_token_issued | tail -n 1
```

ログの形式は [ウォレットのページの §8](ha-ssi-wallet.md#8-policytoken-でデータを書き込む) と同じで、`"message"` に次の内容が入ります。

```
service_token_issued jti=... token=... dataset=home/env/temperature ttl=3600s
```

`token=` の値が ServiceToken です。

## 4. ServiceToken で連続 ingest

```bash
SERVICE='<service_token>'

for i in 1 2 3 4 5; do
  curl -s -X POST http://$HOST_IP:8080/platform/ingest \
    -H "Authorization: Bearer $SERVICE" \
    -H "Content-Type: application/json" \
    -d "{\"dataset_id\":\"home/env/temperature\",\"value\":$((20 + i))}"
  echo
done
```

5 件すべてが `{"status":"received","count":N}` を返せば成功です (N は publisher を起動してから取り込んだ行の数で、1 件ごとに増えます)。

PolicyToken のように 2 回目で `403 policy_token_already_consumed` にはなりません。

## 5. write_count を audit log で確認

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=5" | python3 -m json.tool
```

結果は新しい順のリストで、各 ingest が 1 行ずつ記録されます。次は先頭の 1 行 (5 回目の ingest) だけを示した抜粋です。残りの行は `...` で省略しています:

```json
[
    {
        "id": ...,
        "ts": "...",
        "action": "allow",
        "subject_did": "did:jwk:...",
        "dataset_id": "home/env/temperature",
        "purpose": "write_continuous",
        "reason": "service_token_used:<jti>:5",
        "message_hash": "",
        "raw_topic": "platform/ingest",
        "holder_did": "did:jwk:...",
        "vc_hash": null,
        "presentation_verified": "allow"
    },
    ...
]
```

`reason` 末尾の数字は `write_count` です。5 回 ingest すれば、新しい順に 5〜1 が並びます。

## 6. エラーケース

| 状況 | HTTP | `detail` |
| --- | --- | --- |
| 期限切れ (1 時間経過) | 401 | `service_token_expired` |
| dataset 不一致 | 403 | `service_token_dataset_mismatch` |
| 未知のトークン | 401 | `policy_token_unknown` (Stage 1 互換のため) |

未知トークンが `service_*` ではなく `policy_*` を返すのは意図的で、
Stage 1 ハンズオン (PolicyToken のみ知る参加者) のエラーメッセージ
互換を保っています。

## 停止

次のページ [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) に進む場合は、publisher を止めずに進めて構いません。そのページの Step 4 で、`ssi-wallet` と `mv-bridge` のプロファイルを付けて起動し直します。ここで終える場合は、次のコマンドで止めます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

## よくある問題

- ConsentVC / ViewerVC / ServiceVC は別々の VC で、流用できない
- ServiceToken は ViewerToken と TTL も用途も違う。`/platform/ingest`
  だけで使える (read 側 `/platform/data` は ViewerToken のみ)
- ServiceVC は M2M 想定。スマホウォレットで持つことも可能だが、
  本来は publisher に組み込まれた holder が保持する

## 三つの VC とトークンの対比

| | ConsentVC (Stage 1) | ViewerVC (Stage 3) | ServiceVC (Stage 4 prep) |
| --- | --- | --- | --- |
| 用途 | 書き込み認可 | 読み出し認可 | M2M 連続書き込み |
| 想定保持者 | 人 (人間ユーザ) | 人 (閲覧者) | サービス (publisher 等) |
| トークン | PolicyToken | ViewerToken | ServiceToken |
| TTL | 5 分 | 60 秒 | 1 時間 |
| 利用回数 | 1 回 | TTL 内は何度でも | TTL 内は何度でも |
| 対象 API | `POST /platform/ingest` | `GET /platform/data` | `POST /platform/ingest` |
| VC claim | `allowed_purposes` | `allowed_actions=[read]` | `allowed_actions=[write_continuous]` |

## このハンズオンの限界 (将来課題)

- **publisher 内蔵 holder は未実装**: 本来は publisher が起動時に
  自動的に ServiceVC を取得・提示し、ServiceToken を内部保持して
  各 ingest に添える流れが理想です。現状は人手 (実機 wallet + curl) で
  代用しています
- **ServiceToken の自動更新ループ**: TTL 切れの 5 分前に再提示する
  バックグラウンド処理は未実装
- **ServiceVC の発行ガバナンス**: 誰が ServiceVC を発行するかのポリシー
  (今は publisher 自身が単独で発行) は将来検討

これらを実装すると、LLM Planner (Stage 4 として計画) が plan の各ステップを
実行する際の認可を、VC で証明できるようになります。本ページを Stage 4 prep と
呼ぶのはこのためです。

## 関連

- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md): 人による 1 回だけの書き込みの認可
- [データ閲覧者の認証 (Viewer VC / Stage 3)](ha-ssi-viewer.md): 人による複数回の読み出しの認可
- [検知イベントだけを共有する](webcam-event-sharing.md#補論-ウォレットモードによる認可) または [防災イベントを共有する](environment-disaster.md#補論-ウォレットモードによる認可) の補論:
  ServiceVC を使わない 1 件単発 wallet モード

## 次に進む

次は 2.4 の [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) です ([ハンズオン](index.md#24-マーケットプレイス--ウォレット-v2-経路))。

- publisher は動かしたままで構いません。次のページの Step 4 で、`ssi-wallet` と `mv-bridge` のプロファイルを付けて起動し直します。
- 最短起動の IPFS は止めたままにします。IPFS と publisher は、どちらもポート 8080 を使うためです。
- 次のページの Step 1 では、Hardhat ノードを新しく起動します。最短起動の Hardhat ノードと mediator が動いている場合は、そこで止めます。
