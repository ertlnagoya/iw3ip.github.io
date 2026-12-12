# データ閲覧者の認証 (Viewer VC / Stage 3)

[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) では書き込み側を VC で保護しました。ここでは読み出し側を VC で保護します。

> **やること**: ViewerVC を提示して読み出しを許可してもらう
>
> **前提**: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) を済ませていること
>
> **起動しておくもの**: 2.2 で起動した publisher (`ssi-wallet` プロファイル)。止めた場合は手順 1 で起動します。最短起動の IPFS は止めておきます (ポート 8080 が重なるため)
>
> **使うもの**: PC + スマホ (iw3ip-wallet)
>
> **所要時間**: 約 45 分

!!! note "このページの位置付け"
    - Part 2 の 2.3 (Stage 3) です ([ハンズオン](index.md#23-役割の分離--閲覧と書き込みを分ける))。2.3 には、このページと [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) の 2 ページがあります。
    - [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (PolicyToken による書き込み認可) を済ませた前提で進めます。本ページでは **読み出し** を VC で保護する Stage 3 を扱います。
    - このページに出てくる「Phase 3」は基盤の発展段階を指し、学習の順番ではありません ([ハンズオン](index.md#part-phase-stage))。
    - 前のページ: [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) (2.2)
    - 次のページ: [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) (2.3)

!!! tip "dataset の選択"
    本ハンズオンの例は `home/env/temperature` で書かれていますが、Stage 0
    [検知イベントだけを共有する](webcam-event-sharing.md) と同じ
    `home/event/possible_littering` でも動作します
    ([viewer-possible-littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/viewer-possible-littering.json)
    の Presentation Definition (PD) が登録済み)。一連のハンズオンを通して同じ dataset を使いたい場合はそちらを選んでください。

## 目的

ConsentVC が「書き込み (ingest) を許可する VC」だったのに対し、
**ViewerVC** は「読み出し (data 取得) を許可する VC」です。
ウォレットで ViewerVC を提示 → 短命 ViewerToken を受領 →
`/platform/data` API でセンサーデータを取得する流れを試します。

パイプライン:

`スマホウォレット (ViewerVC保持) -> OID4VP Verifier -> ViewerToken -> /platform/data`

次の図は、提示する VC によって、受け取るトークンと使える API が分かれる様子です。

```mermaid
flowchart LR
  subgraph WAL["スマホウォレット"]
    CVC["ConsentVC<br>allowed_purposes"]
    VVC["ViewerVC<br>allowed_actions: read"]
  end
  subgraph PUB["publisher"]
    VER["/verifier/response<br>提示された VC を検証"]
    PT["PolicyToken<br>5 分、1 回だけ"]
    VT["ViewerToken<br>60 秒、何度でも"]
    ING["POST /platform/ingest<br>(書き込み)"]
    DATA["GET /platform/data<br>(読み出し)"]
  end
  CVC -->|"提示"| VER
  VVC -->|"提示"| VER
  VER -->|"ConsentVC のとき"| PT
  VER -->|"ViewerVC のとき"| VT
  PT --> ING
  VT --> DATA
  PT -.->|"401 viewer_token_unknown"| DATA
  linkStyle 6 stroke:#c0392b,color:#7b241c
```

`/platform/data` が受け付けるのは ViewerToken だけです。PolicyToken と ViewerToken は publisher の中で別々に管理されているため、ConsentVC から得た PolicyToken を使うと `viewer_token_unknown` になります (点線)。

## このページで分かること

- 「書き込み VC」と「読み出し VC」を分ける理由
- ViewerVC を OID4VCI [1] で発行し、OID4VP [2] で提示する
- ViewerToken の TTL (有効期間) は 60 秒で、TTL 内は何度でも使えること
- `/platform/data` で取得した行が監査ログに残る様子

## 必要な環境

- [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) の §1〜§8 を一度通している
- publisher が `main` ブランチのコードで起動している
- スマホで `iw3ip-wallet` が使える
- コマンド中の `$HOST_IP` と URL 中の `<HOST_IP>` は、PC の LAN IP を表します。使うターミナルごとに、最初に `export HOST_IP='<PC の LAN IP>'` を実行してください (IP の調べ方は [ハンズオン](index.md#host-ip) を参照)。ブラウザやスマホに入力する URL の `<HOST_IP>` は、同じ IP に置き換えます

## 関連リポジトリ

- [Blockchain_IoT_Marketplace](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace) — publisher (OID4VCI/OID4VP)
- [iw3ip-wallet](https://github.com/ertlnagoya/iw3ip-wallet) — モバイル SSI ウォレット

## 最短ルート

1. publisher を起動
2. ConsentVC でデータを書き込む（Stage 1 のおさらい）
3. ViewerVC を発行 → ウォレットに保存
4. ViewerVC を提示 → ViewerToken 取得
5. `/platform/data` で取得 → 監査ログ確認

## 1. 起動

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet up --build -d
curl http://$HOST_IP:8080/health
```

`/.well-known/openid-credential-issuer` に **`ConsentVC` と `ViewerVC` の両方** が登録されていることを確認します。

```bash
curl -s http://$HOST_IP:8080/.well-known/openid-credential-issuer | python3 -m json.tool | grep -E -A2 'ConsentVC|ViewerVC'
```

出力に `"ConsentVC": {` と `"ViewerVC": {` の行があれば登録されています。`PurchaseViewerVC` など、名前に `ViewerVC` を含む別の VC の行も一緒に出ます。

## 2. ConsentVC でデータを書き込む（おさらい）

[データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md#5-verifier-qr-で提示) の §5〜§8 と同じ手順で
ConsentVC を提示 → PolicyToken 取得 → `/platform/ingest` でデータを書き込みます。
書き込んだデータが §5 で読み出しの対象になります。

## 3. ViewerVC を発行

PC ブラウザで:

```txt
http://<HOST_IP>:8080/issuer/offer?type=ViewerVC&dataset_id=home/env/temperature
```

ConsentVC のときと同じ流れですが、`type=ViewerVC` を指定します。
表示された QR をスマホウォレットで読み取り、ViewerVC を保存します (iPhone と Mac の組み合わせなら、deeplink を AirDrop で送ることもできます)。

ウォレット内で別カードとして表示されることを確認してください。
Claim:

- `dataset_id`: `home/env/temperature`
- `allowed_actions`: `["read"]`

## 4. ViewerVC を提示

PC ブラウザで:

```txt
http://<HOST_IP>:8080/verifier/request?dataset_id=home/env/temperature&vc_kind=ViewerVC
```

`vc_kind=ViewerVC` の query が ConsentVC 用 PD ではなく **viewer-temperature.json** を選ばせます。

QR または deeplink でウォレットを開き、ViewerVC を選んで提示します。

ウォレットが受け取るレスポンス (参考。PC のブラウザには表示されません):

```json
{
  "status": "allowed",
  "dataset_id": "home/env/temperature",
  "vc_kind": "ViewerVC",
  "viewer_token": "Xa9Hk...",
  "viewer_token_jti": "1f2c...",
  "expires_in": 60,
  "allowed_views": ["event"],
  "redirect_uri": "http://<HOST_IP>:8080/viewer?vt=Xa9Hk...&ds=home/env/temperature"
}
```

## 5. /platform/data でデータを取得

`viewer_token` は `/verifier/response` のレスポンスとしてウォレットに返るため、PC のブラウザには表示されません。提示が終わったら publisher のログを確認し、`viewer_token_issued` の行にある `token=` の後ろの値をコピーします。ログの形式は [ウォレットのページの §8](ha-ssi-wallet.md#8-policytoken-でデータを書き込む) と同じです。

```bash
docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep viewer_token_issued | tail -n 1
```

トークンの有効期限 (TTL) は 60 秒です。ログに出てから 60 秒以内に次の curl を実行してください。間に合わなかった場合は、§4 の提示からやり直します。

```bash
TOKEN='<viewer_token>'

curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST_IP:8080/platform/data?dataset_id=home/env/temperature" | python3 -m json.tool
```

期待結果:

```json
{
    "dataset_id": "home/env/temperature",
    "count": 1,
    "read_count": 1,
    "seller_did": null,
    "allowed_views": [
        "event"
    ],
    "rows": [
        {
            "dataset_id": "home/env/temperature",
            "purpose": "research",
            "value": 21.4
        }
    ]
}
```

`rows` には、これまでに書き込んだ行が入ります。`count` は `rows` の件数なので、これまでに書き込んだ件数で変わります (§2 で 1 回書き込んだだけなら 1)。前のページ [データ提供者の認証 (Consent VC / Stage 1)](ha-ssi-wallet.md) の §8 から publisher を止めずに続けている場合は、そのとき書き込んだ行も入るため 2 になります。

`read_count` は同じトークンで何回 read したかを示します。
TTL (60 秒) 内であれば連続呼び出し可能で、呼ぶたびに `read_count` が 1 ずつ増えます。

## 6. エラーケース

| 状況 | HTTP | `detail` |
| --- | --- | --- |
| ヘッダ無し | 401 | `missing_authorization_header` |
| 未知のトークン | 401 | `viewer_token_unknown` |
| 期限切れ (60 秒経過) | 401 | `viewer_token_expired` |
| query の `dataset_id` がトークンと不一致 | 403 | `viewer_token_dataset_mismatch` |
| ConsentVC の PolicyToken を使った | 401 | `viewer_token_unknown` (PolicyToken と ViewerToken は別々に管理されているため) |

期限切れの確認:

```bash
sleep 65
curl -i -H "Authorization: Bearer $TOKEN" \
  "http://$HOST_IP:8080/platform/data?dataset_id=home/env/temperature"
# → 401 viewer_token_expired
```

## 7. 監査ログ

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=10" | python3 -m json.tool
```

結果は新しい順のリストです。§6 で期限切れを確かめた場合は、先頭の行は `"action": "deny"`、`"reason": "viewer_token_expired"` です。ほかのエラーケースを試した場合も、その `deny` の行が先に並びます。ViewerVC 経由の read の行は、その後ろにあります。read の行だけを見るには、`reason` で絞り込みます。

```bash
curl -s "http://$HOST_IP:8080/audit/logs?limit=10" | python3 -m json.tool | grep viewer_token_used
```

ViewerVC 経由の read は次のように記録されます (read の 1 行だけを示し、残りは `...` で省略しています):

```json
[
    {
        "id": ...,
        "ts": "...",
        "action": "allow",
        "subject_did": "did:jwk:...",
        "dataset_id": "home/env/temperature",
        "purpose": "read",
        "reason": "viewer_token_used:1f2c...:1:views=event",
        "message_hash": "",
        "raw_topic": "platform/data",
        "holder_did": "did:jwk:...",
        "vc_hash": null,
        "presentation_verified": "allow"
    },
    ...
]
```

`reason` は `viewer_token_used:<jti>:<read_count>:views=<allowed_views>` の形です。同じ token で 3 回 read すれば、`read_count` が 1, 2, 3 の 3 行が並びます。

## ConsentVC との対称性

| 項目 | ConsentVC (Stage 1) | ViewerVC (Stage 3) |
| --- | --- | --- |
| 用途 | 書き込み認可 | 読み出し認可 |
| 提示先 | `/verifier/request?vc_kind=ConsentVC` | `/verifier/request?vc_kind=ViewerVC` |
| 取得トークン | PolicyToken | ViewerToken |
| TTL | 5 分 | 60 秒 |
| 利用回数 | 1 回 (single-use) | TTL 内なら N 回 |
| 対象 API | `POST /platform/ingest` | `GET /platform/data` |
| audit `raw_topic` | `platform/ingest` | `platform/data` |
| VC claim | `allowed_purposes` | `allowed_actions` |

## 停止

次のページ [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) に進む場合は、止めずにそのまま進めます。ここで終える場合は、次のコマンドで止めます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

## 拡張ヒント

- **ViewerVC の有効期限**: VC 自体に短い `exp` を入れて期限管理 (revoke は未実装。実装する場合は組み合わせる)
- **dataset 横断 ViewerVC**: `allowed_actions: ["read"]` に加えて `dataset_ids: [...]` を持つ「複数 dataset 対応 VC」を発行する
- **Phase 3 連携**: [AI に手順を考えさせる (LLM Planner)](llm-planner.md) が plan 実行時に必要な dataset の ViewerToken を自動取得するフローへ拡張

## よくある問題

- ConsentVC と ViewerVC は別の VC で、ConsentVC を提示しても `/platform/data` は読めない
- `/platform/data` は ViewerToken のみ受け付ける（PolicyToken は通らない）
- ViewerToken は TTL 60 秒。連続閲覧で期限が切れたら再提示が必要

## トラブル時

- 症状: `no_presentation_definition_for_dataset` が返る
  - 確認: `examples/ssi_wallet/viewer-<dataset>.json` が存在するか
  - 確認: `iw3ip_vc_kind: "ViewerVC"` が PD に書かれているか
- 症状: ウォレットが「該当 VC なし」と表示
  - 確認: ConsentVC ではなく ViewerVC を発行・保存しているか
  - 確認: `vc_kind=ViewerVC` を `/verifier/request` に渡しているか
- 症状: `/platform/data` が 401 viewer_token_unknown
  - 確認: PolicyToken (write 用) を間違えて使っていないか
  - 確認: ViewerToken を正しくコピーしたか (途中で切れていないか)
  - 確認: 提示のあとで publisher を作り直していないか (ViewerToken と書き込んだデータは publisher のメモリにあり、作り直すと消える。§2 の書き込みからやり直し、§4 で提示し直す)
- 症状: `/platform/data` が 401 viewer_token_expired
  - 対応: TTL (60 秒) が切れている。§4 の提示からやり直す

## 次に進む { #次のステップ }

次は、2.3 のもう 1 つのページ [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) です ([ハンズオン](index.md#23-役割の分離--閲覧と書き込みを分ける))。

- publisher は `ssi-wallet` プロファイルのまま動かしておきます。次のページの手順 1 でも同じコマンドで起動します。止めた場合も、その手順 1 で起動し直せます。
- 最短起動の IPFS は止めたままにします。IPFS と publisher は、どちらもポート 8080 を使うためです。

ViewerVC は **dataset を直接指定して読む** 形でした。ほかの認可の形は、次のページで扱います。

- [機器間での連携認証 (Service VC / Stage 4 prep)](ha-ssi-service.md) — 機器からの連続書き込み (ServiceVC)
- [購入後に証明書をウォレットへ渡す (Bridge / Stage 5)](marketplace-vc-bridge.md) — 購入と結びついた読み出し (PurchaseViewerVC)
- [ServiceVC で書いたデータを PurchaseViewerVC で読み出す (Stage 6)](marketplace-vc-end-to-end.md) — Stage 1〜5 の総合演習
- [出品者の身元を裏付ける (Seller VC / Stage 7)](marketplace-seller-vc.md) — 出品者の身元の管理

## 参考文献

[1] OpenID Foundation, "OpenID for Verifiable Credential Issuance 1.0," <https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html>

[2] OpenID Foundation, "OpenID for Verifiable Presentations 1.0," <https://openid.net/specs/openid-4-verifiable-presentations-1_0.html>
