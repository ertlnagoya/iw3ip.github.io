# 画像の来歴を証明する (C2PA / Stage P)

カメラで撮った画像に、C2PA [1] の規格に沿った「来歴」を付けて電子署名します。次に、ぼかした Tier 2 の画像を作ります。Tier 2 の画像は元の画像とのつながりを保ちますが、カメラ ID やぼかす前の画像は含みません。このことを、プログラムを動かして見ていきます。

> **やること**: 撮影画像に来歴を付けて署名する。Tier 2 のブラー画像の来歴から、個人につながる情報が消えていることと、改ざんが見破れることを見る
>
> **前提**: Python 3.10 以上が使えること。publisher、ブロックチェーン、スマホのウォレットは使いません
>
> **起動しておくもの**: なし。Python のプログラムだけで動きます
>
> **使うもの**: PC (USB ウェブカメラまたは内蔵カメラは任意)
>
> **所要時間**: 約 30〜40 分

!!! note "このページの位置付け"
    - Part 2 の 2.5 の 4 ページ目です ([ハンズオン](index.md#25-信頼度に応じた段階アクセス-stage-t--p))。
    - [C2PA 来歴パイプライン — カメラ映像とセンサーデータの来歴証明 (Stage P 設計仕様)](../design/c2pa-provenance-spec.md) の P0 (最初の段階) を手元で動かすハンズオンです。
    - C2PA の仕組みと用語は、設計仕様の §2「C2PA の基本」で説明しています。Tier 1〜3 の考え方は [信頼度に応じて見せる中身を変える (DataUserVC / Stage T)](data-user-vc-tiered.md) で扱いました。
    - 前のページ: [意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md)
    - 次のページ: [来歴を publisher とチェーンにつなぐ (C2PA / Stage P の P1・P2)](c2pa-provenance-publisher.md)。publisher に組み込んで動かす段階 (P1・P2) を扱います。

## 目的

監視カメラの画像を犯罪の手がかりや防災の情報として共有するには、「この画像は本物か」に答えられる必要があります。
このハンズオンでは、画像に「誰が、いつ、どう撮って、どう加工したか」を書いた来歴 (マニフェスト) を付けて署名します。受け取った人は、その来歴を検証して、本物かどうかを自分で判断できます。
もう 1 つ、来歴そのものから個人につながる情報が漏れる問題と、その防ぎ方も扱います。

## このページで分かること

- 画像に来歴を付けて署名し、検証する流れ
- 検証の結果の `Valid` と `Trusted` の違い
- ぼかした画像の来歴に、元の画像のサムネイルやカメラ ID が既定では付いてくること、それを取り除く方法 (削除、redaction)
- 画像を 1 バイトでも書き換えると、検証で見破れること

## つまずきやすい点

- `Valid` は「署名とハッシュは正しい」という意味で、署名した人を信頼してよいかは含みません。信頼する認証局 (CA) を登録したときだけ `Trusted` になります
- このハンズオンで作る証明書と鍵は、手元で試すためのものです。本番では使えず、ほかの人の検証ツールでは「信頼されていない署名者」と表示されます
- ウェブカメラは、開いた直後のフレームを黒で返すことがあります。プログラムは明るいフレームが出るまで最大で約 3 秒待ちます
- 撮った画像と鍵は `out/` と `certs/` に保存されます。どちらも git の対象外なので、誤ってコミットされることはありません

## 必要な環境 { #前提 }

- 教材リポジトリ `~/program/Blockchain_IoT_Marketplace` を手元に用意している ([環境構築](../setup/index.md))
- Python 3.10 以上が使える
- ウェブカメラで撮る場合 (§6) は、PC からカメラが使える。macOS では、使うターミナルのアプリにカメラの使用を許可する (システム設定 → プライバシーとセキュリティ → カメラ)

## 演習用プログラム

- [証明書を作るプログラム (make_test_certs.py)](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/c2pa_provenance/make_test_certs.py)
- [署名と検証を確かめるプログラム (p0_sign_verify.py)](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/c2pa_provenance/p0_sign_verify.py)
- [演習説明 (README)](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/c2pa_provenance/README.md)

`p0_sign_verify.py` は、撮影画像への署名、Tier 2 のブラー画像の作成、検証までを 1 回で行い、11 項目の確認の結果を `PASS` / `FAIL` で表示します。

## 最短ルート

最初は次の 4 手順で十分です。

1. 仮想環境 (venv) を作り、C2PA の SDK を入れる (§1)
2. テスト用の証明書を作る (§2)
3. プログラムが描いた絵で署名と検証を一通り動かし、`all checks passed` と表示されるのを見る (§3)
4. 来歴の中身を表示して、Tier 2 の画像からカメラ ID が消えていることを自分の目で見る (§4)

その後の分岐:

- 改ざんが見破れることを自分の手で試したい場合: §5 へ進みます
- 実際のカメラ画像で試したい場合: §6 へ進みます

## 1. 準備

教材リポジトリのトップで仮想環境を作り、C2PA の Python 版の SDK (Software Development Kit、プログラムから使う部品集。c2pa-python [2]) と、画像を扱う Pillow、鍵を扱う cryptography を入れます。

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 -m venv .venv
source .venv/bin/activate
python -m pip install c2pa-python pillow cryptography
```

すでに `.venv` がある場合は、`source .venv/bin/activate` のあとに `python -m pip install ...` だけを実行します。uv などで作った `.venv` では `No module named pip` と表示されることがあります。その場合は「トラブル時」のとおり、`python -m ensurepip` を実行してからやり直します。新しく開いたターミナルでは、§2 以降のコマンドの前に、教材リポジトリのトップへ移動してから仮想環境を有効にします。§2 以降のコマンドは、教材リポジトリのトップから相対パスでファイルを指定しています。

```bash
cd ~/program/Blockchain_IoT_Marketplace
source .venv/bin/activate
```

`pip install` ではなく `python -m pip install` と書くのは、仮想環境の作り方によっては `pip` コマンドが無く、PC に前から入っている別の `pip` が呼ばれてしまうことがあるためです。`python -m pip` なら、必ず仮想環境の Python に入ります。

入ったかどうかを調べます。

```bash
python -c "import c2pa; print(c2pa.sdk_version())"
```

`0.92.4` のような版の番号が表示されれば成功です (表示は一例です。番号は入れた時期によって変わります)。

## 2. テスト用の証明書を作る

C2PA の署名には、認証局 (CA) が発行した証明書が要ります。本番では C2PA が認めた CA から証明書を受け取りますが、このハンズオンでは自分で CA を作り、その CA でゲートウェイ (カメラの隣で署名する機器) の証明書を発行します。

```bash
python examples/hands_on/c2pa_provenance/make_test_certs.py
```

次のように表示されます (パスは環境によって変わります)。

```
wrote .../examples/hands_on/c2pa_provenance/certs/ca.pem, chain.pem, gw.key (CN=iw3ip-gateway), publisher_chain.pem, publisher.key (CN=iw3ip-publisher)
```

このページで使う 3 つのファイルの役割は次のとおりです。

| ファイル | 中身 | 役割 |
| --- | --- | --- |
| `ca.pem` | 自分で作った CA の証明書 | 検証する側が「この CA を信頼する」と登録する |
| `chain.pem` | ゲートウェイの証明書と CA の証明書 | 署名と一緒に画像に埋め込まれ、誰が署名したかを示す |
| `gw.key` | ゲートウェイの秘密鍵 | 署名に使う。人に渡してはいけない |

`publisher_chain.pem` と `publisher.key` は、publisher の証明書 (CN は `iw3ip-publisher`) と秘密鍵です。同じ CA が発行します。このページでは使わず、[来歴を publisher とチェーンにつなぐ (C2PA / Stage P の P1・P2)](c2pa-provenance-publisher.md) で、publisher が Tier 2 の画像に署名するのに使います。このページでは、Tier 2 の画像もゲートウェイの鍵で署名します。

証明書と署名の関係は、次の図のとおりです。検証する側が `ca.pem` を「信頼する CA」として登録していれば、その CA が発行した証明書で付けた署名は `Trusted` になります。登録していなければ、署名が正しくても `Valid` 止まりです。

```mermaid
flowchart LR
  CA["自分で作った CA<br>(ca.pem)"] -->|"発行"| GW["ゲートウェイの証明書<br>(chain.pem、鍵は gw.key)"]
  CA -->|"発行"| PB["publisher の証明書<br>(次のページで使う)"]
  GW -->|"署名"| IMG["capture.jpg の来歴"]
  V["検証する側"] -->|"信頼する CA として登録"| CA
  V -->|"検証"| IMG
```

証明書の名前 (CN) は `iw3ip-gateway` で、カメラ ID (`cam01`) を含みません。証明書の名前は、あとで作るブラー画像からも削除できないためです (§4)。

## 3. 署名と検証を一通り動かす

プログラムが描いた公園の絵 (人とペットボトル) を使って、一通り動かします。

```bash
python examples/hands_on/c2pa_provenance/p0_sign_verify.py
```

成功すると、次のように表示されます。1 行目の版の番号は一例で、環境によって変わります (`c2pa-python 0.38.1 / c2pa-rs 0.91.3` などと表示されることがあります)。

```
c2pa-python 0.39.1 / c2pa-rs 0.92.4
[PASS] capture without trust anchor is Valid + untrusted  (Valid)
[PASS] capture with test CA is Trusted  (Trusted)
[PASS] custom assertions are in the capture manifest  (c2pa.actions.v2, jp.ertl.iw3ip.capture, jp.ertl.iw3ip.sensor)
[PASS] Tier 2 derivative is Trusted  (Trusted)
[PASS] capture/sensor assertions are redacted  (leaked=[])
[PASS] no unblurred thumbnail via the ingredient
[PASS] capture manifest thumbnail is redacted
[PASS] capture title has no camera ID  (capture.jpg)
[PASS] signer certificate name has no camera ID  (iw3ip-gateway)
[PASS] camera ID appears nowhere in the Tier 2 bytes  (0 hit(s))
[PASS] one flipped byte makes the derivative Invalid  (Invalid)

outputs: .../out/capture.jpg, .../out/tier2.jpg
all checks passed
```

プログラムの処理の流れは、次の図のとおりです。

```mermaid
flowchart LR
  IMG["画像\n(ダミー / ファイル / カメラ)"] --> SIGN["来歴を付けて署名\ncapture.jpg"]
  SIGN --> V1["検証\nValid / Trusted"]
  SIGN --> BLUR["ぼかして来歴の一部を削除\ntier2.jpg"]
  BLUR --> V2["漏れの確認と検証"]
  V2 --> TAMP["1 バイト書き換えて検証\nInvalid"]
```

図の各段階で、プログラムは次のことをしています。

1. **撮影画像に署名する**: 画像に、撮ったこと (`c2pa.actions`)、カメラ ID と撮影時刻 (`jp.ertl.iw3ip.capture`)、センサー値 (`jp.ertl.iw3ip.sensor`) を書いた来歴を付け、ゲートウェイの鍵で署名して `out/capture.jpg` に保存します
2. **検証する**: CA を登録せずに検証すると `Valid` (署名は正しいが、署名した人を信頼してよいかは分からない)、`ca.pem` を登録して検証すると `Trusted` になります (1〜2 番目のチェック)。来歴に独自のアサーション (`jp.ertl.iw3ip.capture` と `jp.ertl.iw3ip.sensor`) が入っていることも調べます (3 番目のチェック)
3. **Tier 2 のブラー画像を作る**: 画像全体をぼかし、元の画像を「素材 (ingredient)」として参照する来歴を付けて `out/tier2.jpg` に保存します。このとき、元の来歴からサムネイル、カメラ ID、センサー値を削除 (redaction) します
4. **漏れが無いかを調べる**: Tier 2 の画像の検証が `Trusted` になるかを調べます (4 番目のチェック)。次に、Tier 2 の画像の来歴に、元の画像のサムネイル、カメラ ID、センサー値が残っていないかを調べます (5〜10 番目のチェック)
5. **改ざんを見破れるかを試す**: Tier 2 の画像を 1 バイトだけ書き換えて検証し、`Invalid` になるかを調べます (11 番目のチェック)

保存された 2 枚の画像は、次のようになります (左が撮影画像、右がぼかした Tier 2 の画像)。見た目はぼかしただけですが、右の画像の中には、左の画像の来歴の一部が入っています。中身は §4 で表示します。

![プログラムが描いた撮影画像 (capture.jpg) と、ぼかした Tier 2 の画像 (tier2.jpg)](../assets/c2pa-capture-vs-tier2.png)

!!! note "ぼかしについて"
    このハンズオンのプログラムは、顔を検出せずに画像全体をぼかします。来歴の `jp.ertl.iw3ip.derivation` には、publisher と設計仕様に合わせて `kind` が `face_blur` と記録されますが、実際にぼかしているのは画像全体です。顔だけをぼかす処理は、[意味レベルで段階化する (VLM と意味的中間表現 / Stage T)](data-user-vc-tiered-semantic.md) の顔ブラーで扱いました。

## 4. 来歴の中身を見る

来歴の中身を、自分の目で見てみます。次のコマンドは、2 つの画像の来歴を読み、含まれているマニフェストとアサーションを表示します。

```bash
python - <<'EOF'
import json
import c2pa
for name in ["capture", "tier2"]:
    path = f"examples/hands_on/c2pa_provenance/out/{name}.jpg"
    store = json.loads(c2pa.Reader(path).json())
    print(f"=== {name}.jpg")
    for label, m in store["manifests"].items():
        mark = "(this file)" if label == store["active_manifest"] else "(ingredient)"
        print(" ", mark, "title:", m.get("title"), "| signer:", m["signature_info"].get("common_name"))
        print("    assertions:", [a["label"] for a in m["assertions"]])
        for a in m["assertions"]:
            if a["label"] == "jp.ertl.iw3ip.capture":
                print("    camera:", a["data"])
EOF
```

次のように表示されます (`(this file)` と `(ingredient)` の順は入れ替わることがあります)。

```
=== capture.jpg
  (this file) title: capture.jpg | signer: iw3ip-gateway
    assertions: ['c2pa.actions.v2', 'jp.ertl.iw3ip.capture', 'jp.ertl.iw3ip.sensor']
    camera: {'camera_id': 'cam01', 'captured_at': '...', 'gateway_did': 'did:jwk:<gateway>'}
=== tier2.jpg
  (ingredient) title: capture.jpg | signer: iw3ip-gateway
    assertions: ['c2pa.actions.v2']
  (this file) title: tier2.jpg | signer: iw3ip-gateway
    assertions: ['c2pa.actions.v2', 'jp.ertl.iw3ip.derivation']
```

見るところは次の 3 つです。

- `capture.jpg` の来歴には、カメラ ID (`cam01`) と撮影時刻が入っています
- `tier2.jpg` には、元の画像の来歴が `(ingredient)` として入っており、「この画像は元の画像から作られた」ことが分かります
- ただし、`(ingredient)` に残っているのは `c2pa.actions.v2` (撮ったという記録) だけで、カメラ ID、センサー値、サムネイルは削除されています。それでも `tier2.jpg` の検証は `Trusted` のままです

削除しても署名が壊れないのは、元の来歴の署名が、各アサーションの**ハッシュ**に対して付いているためです。署名の対象は、ハッシュを並べた「クレーム」です。アサーションの中身を取り除いても、クレームとその署名は変わりません (次の図)。詳しくは設計仕様の §5.3 を参照してください。

```mermaid
flowchart LR
  SIG["撮影画像の署名<br>(iw3ip-gateway)"] -->|"署名の対象"| CL["クレーム<br>各アサーションのハッシュと<br>画素のデータのハッシュ"]
  CL -.->|"ハッシュ"| A1["c2pa.actions<br>(残る)"]
  CL -.->|"ハッシュ"| A2["jp.ertl.iw3ip.capture<br>(中身を削除)"]
  CL -.->|"ハッシュ"| A3["jp.ertl.iw3ip.sensor<br>(中身を削除)"]
  CL -.->|"ハッシュ"| A4["c2pa.thumbnail.claim<br>(中身を削除)"]
  classDef removed fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class A2,A3,A4 removed
```

`(ingredient)` の `title` と `signer` は、削除できずに残っています。そのため、撮影画像の題名 (`capture.jpg`) と証明書の名前 (`iw3ip-gateway`) には、カメラ ID を入れていません。

## 5. 改ざんしてみる

§3 の 11 番目のチェックと同じことを、自分の手で試します。`tier2.jpg` の画素のデータを 1 バイトだけ書き換えた `tampered.jpg` を作り、元の画像と並べて検証します。

```bash
python - <<'EOF'
import c2pa
out = "examples/hands_on/c2pa_provenance/out/"
data = bytearray(open(out + "tier2.jpg", "rb").read())
data[-10] ^= 0xFF
open(out + "tampered.jpg", "wb").write(data)
for name in ["tier2.jpg", "tampered.jpg"]:
    reader = c2pa.Reader(out + name)
    codes = [s["code"] for s in reader.get_validation_results()["activeManifest"]["failure"]]
    print(name, reader.get_validation_state(), codes)
EOF
```

次のように表示されます。

```
tier2.jpg Valid ['signingCredential.untrusted']
tampered.jpg Invalid ['signingCredential.untrusted', 'assertion.dataHash.mismatch']
```

このコマンドは CA を登録せずに検証しているので、元の画像も `Trusted` ではなく `Valid` (`signingCredential.untrusted`) になります。書き換えた画像には、それに加えて `assertion.dataHash.mismatch` (画素のデータのハッシュが合わない) が出て、`Invalid` になります。見た目では分からない 1 バイトの違いです。

## 6. ウェブカメラで撮る

実際のカメラの画像で、同じ確認を行います。OpenCV を追加で入れてから、`--webcam` を付けて実行します。

```bash
python -m pip install "opencv-python<5"
python examples/hands_on/c2pa_provenance/p0_sign_verify.py --webcam
```

§3 と同じく 11 項目が `PASS` になり、`all checks passed` と表示されれば成功です。撮った画像とブラー画像を開いて見ます (macOS の場合)。

```bash
open examples/hands_on/c2pa_provenance/out/capture.jpg examples/hands_on/c2pa_provenance/out/tier2.jpg
```

手元の画像ファイルを使いたい場合は、`--webcam` の代わりに `--image <ファイルのパス>` を付けます (JPEG か PNG)。

## 成功例

- §3 で 11 項目がすべて `PASS` になり、`all checks passed` と表示される
- §4 で、`tier2.jpg` の `(ingredient)` に `jp.ertl.iw3ip.capture` が無い
- §5 で、`tampered.jpg` が `Invalid` になる

## このハンズオンで確かめられないこと

C2PA が保証するのは「この署名者がこの中身に署名した」ことであり、「写っている内容が事実である」ことではありません。
このハンズオンでは、カメラとゲートウェイ (署名するプログラム) が同じ PC の中にあります。実際の監視カメラでは、カメラからゲートウェイまでの区間で映像を差し替えられると、C2PA では見破れません。この限界と対策の考え方は、設計仕様の §4「信頼の境界」を参照してください。

## トラブル時

- 症状: `ModuleNotFoundError: No module named 'c2pa'`
  - 確認: 仮想環境を有効にしたか (`source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate`)
  - 確認: §1 の `python -m pip install c2pa-python pillow cryptography` を実行したか
- 症状: `No module named pip`
  - 確認: `.venv` を uv など pip を含まない方法で作った場合に起きます。`python -m ensurepip` を実行してから、もう一度 `python -m pip install ...` を実行する
- 症状: `.../certs/chain.pem not found; run make_test_certs.py first`
  - 確認: §2 の `make_test_certs.py` を実行したか
- 症状: `[FAIL] signer certificate name has no camera ID  (iw3ip-gateway-cam01; rerun make_test_certs.py)`
  - 確認: 以前の版の `make_test_certs.py` で作った証明書が残っています。`make_test_certs.py` を実行し直す
- 症状: `webcam capture failed (no camera access, or every frame was black)`
  - 確認 (macOS): システム設定 → プライバシーとセキュリティ → カメラ で、使っているターミナルのアプリが許可されているか。許可したあとはターミナルを起動し直す
  - 確認: 別のアプリがカメラを使っていないか。カメラのレンズがふさがれていないか、部屋が暗すぎないか
  - 確認: `--camera-index 1` などで、別のカメラを試したか
- 症状: `ModuleNotFoundError: No module named 'cv2'`
  - 確認: §6 の `python -m pip install "opencv-python<5"` を実行したか

## 後片付け

このページで作った画像は、`examples/hands_on/c2pa_provenance/out/` に残ります (`capture.jpg`、`tier2.jpg`、§5 の `tampered.jpg`)。§6 でウェブカメラで撮った場合や `--image` を使った場合は、`capture.jpg` と `tier2.jpg` が、その画像 (カメラに写った顔や部屋など) から作られています。不要なら、教材リポジトリのトップで消します。

```bash
cd ~/program/Blockchain_IoT_Marketplace
rm -f examples/hands_on/c2pa_provenance/out/capture.jpg \
      examples/hands_on/c2pa_provenance/out/tier2.jpg \
      examples/hands_on/c2pa_provenance/out/tampered.jpg
```

`certs/` のテスト用の証明書と鍵は、次のページの §1 で作り直します。次のページに進まない場合は、`rm -rf examples/hands_on/c2pa_provenance/certs` で消します。

## 次に進む

次は [来歴を publisher とチェーンにつなぐ (C2PA / Stage P の P1・P2)](c2pa-provenance-publisher.md) です。署名した画像を publisher に送り、来歴をチェーンに記録します。

- 次のページは、このページの §1 で作った仮想環境 (`.venv`) を使います。証明書は、次のページの §1 で作り直します。
- 次のページの §2 で、Hardhat ノードをポート 8545 で起動します。2.4 などで起動した Hardhat ノードが動いていれば、先に Ctrl+C で止めます。
- publisher は、次のページの §3 で C2PA の設定で起動し直します。

## 参考文献

[1] C2PA, "C2PA Technical Specification, Version 2.3," <https://spec.c2pa.org/specifications/specifications/2.3/specs/C2PA_Specification.html>

[2] Content Authenticity Initiative, "c2pa-python: Python binding for c2pa-rs library," GitHub, <https://github.com/contentauth/c2pa-python>
