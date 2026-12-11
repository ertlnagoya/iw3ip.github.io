# 事前準備 (ツールのインストール)

ハンズオンを始める前に、PC へ必要なソフトをインストールして動作確認します。
ここでは、各ツールが必要な理由を一行ずつ添えています。専門用語は、登場する箇所で補足します。

> 既にツールが揃っている場合は、最後の [動作確認チェックリスト](#動作確認チェックリスト) だけ済ませて、次のページ ([実機なしで一連を動かす (HA Demo Simulator)](../hands-on/ha-demo-simulator.md)) に進んで構いません。

## 全体像 — 何のためにツールを入れるのか

ハンズオンでは、PC 上にデータを安全に共有するためのローカル開発環境を構築します。
この環境は次のプロセスで構成されます。

| プロセス | 役割 | 必要なツール |
|---|---|---|
| ローカルブロックチェーン | 売買の取引記録を残す | **Node.js** (`npx hardhat node`) |
| マーケットプレイス UI | 出品・購入のブラウザ画面 | **Node.js** + ブラウザ + **MetaMask** |
| データ保管庫・仲介プロセス | データ本体を置く場所と、出品・購入を仲介するプロセス (`mediator-owner` / `mediator-buyer`) | **Rust** (`cargo run`) |
| 検索用メタデータの保管 | 動画のメタデータを IPFS と PostgreSQL に置き、検索画面から引く | **Docker** (IPFS・PostgreSQL コンテナ) |
| publisher / bridge | 同意の確認、VC の発行と検証、購入の通知 | **Docker** |

これに、ブリッジを動かす Python 3 と、API を呼ぶ curl を加えます。つまり、**Docker / Node.js / Rust / Git / Python 3 / ブラウザ + MetaMask** の 6 つが揃えば環境を構築できます。

## 必須ソフト

### 1. Docker

環境全体をまとめて起動するためのツールです。

- **macOS / Windows**: [Docker Desktop](https://www.docker.com/products/docker-desktop/) をインストールします。GUI 付きで管理が容易です。
- **Linux**: ディストリビューション標準の `docker` パッケージか、公式のインストールスクリプトを使います。
- 公式サイト: <https://www.docker.com/>

> **メモリ設定の注意**: Docker Desktop の Settings → Resources → Memory を確認し、割り当てが **6 GB 未満なら 6 GB 以上** に増やしてください。足りないと一部のコンテナが落ちます。

### 2. Node.js (npm 同梱)

JavaScript の実行環境です。マーケットプレイスの UI とブロックチェーンの起動に使います。

- 公式: <https://nodejs.org/>
- バージョンは **20 系の LTS (Long Term Support)** を選びます (下の動作確認の出力例も v20 です)
- 複数バージョンを切り替える場合は [nvm](https://github.com/nvm-sh/nvm) や [volta](https://volta.sh/) も利用できます

### 3. Rust (cargo 同梱)

データ保管庫 (`simple-storage`) を動かすための言語です。

- 公式 install: <https://www.rust-lang.org/tools/install>
- 次の 1 行のコマンドでインストールできます: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

### 4. Git

教材リポジトリの取得に使います。

- 公式: <https://git-scm.com/>
- macOS は Xcode Command Line Tools に同梱、Linux はディストリ標準でほぼ導入済みです

### 5. ブラウザ + MetaMask 拡張

マーケットプレイスでデータを購入する際に使います。Part 1 (基本) で使用します。

- ブラウザ: Chrome / Edge / Firefox / Brave のいずれでも構いません
- [MetaMask](https://metamask.com/) — 拡張機能をブラウザにインストール
- ローカルチェーンに接続するための Ethereum 系ウォレットです

### 6. Python 3 / curl

HUSKYLENS2 や USB ウェブカメラのブリッジ、演習用プログラム (`problem_program.py` など) は Python 3 で動かします。Part 1 の 1.3 で出品するデータもブリッジで作るため、HA SSI Publisher を選んだ人も必要です。API の呼び出しと応答の確認には `curl` を使います。

- Python は **3.11 以上** が必要です (教材リポジトリの `pyproject.toml` の指定)。`python3 --version` で確かめます
- macOS の Command Line Tools に入っている `python3` は 3.9 なので足りません。Homebrew で `brew install python@3.12` を実行するか、[Python 公式](https://www.python.org/) のインストーラで 3.11 以上を入れます。venv を作るときは `python3.12 -m venv .venv` のようにバージョンを指定します
- macOS / Linux には `curl` が標準で入っています

## 任意 (一部のハンズオンで使う)

進めるハンズオンに応じて追加で必要です。

### jq

API の応答 (JSON) を読みやすく表示するために使います。<https://jqlang.org/> から入手できます。

### スマートフォン + SSI ウォレットアプリ

Part 2 (機能拡張) で、VC (デジタル証明書) を受け取り、保管するために使います。

- iPhone / Android のどちらでも構いません
- 使用するアプリ: **iw3ip-wallet** ([ertlnagoya/iw3ip-wallet](https://github.com/ertlnagoya/iw3ip-wallet))。オープンソースの Sphereon Wallet を fork したものです
- `iw3ip/phase2-consent-vc` ブランチをビルドして端末に入れます。手順は [README.iw3ip.md](https://github.com/ertlnagoya/iw3ip-wallet/blob/iw3ip/phase2-consent-vc/README.iw3ip.md) を参照してください。授業では、講師が用意したビルドを配布する方法もあります
- ストア版の Sphereon Wallet は、VC を受け取った直後の提示で画面遷移に失敗する不具合への修正を含まないため、本サイトのハンズオンでは動作を確認していません
- インストール後の画面例:

| クレデンシャル一覧 | 受け取り画面 |
|---|---|
| ![credential list](../hands-on/images/ha-ssi-wallet/01-credential-list.png){ width="220" } | ![credential offer](../hands-on/images/ha-ssi-wallet/02-credential-offer.png){ width="220" } |

### VS Code + Dev Containers (推奨)

publisher 内部のコードを読みたい人向けです。

- VS Code: <https://code.visualstudio.com/>
- 拡張: [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## 推奨事前知識

無くてもハンズオンは進められますが、あると理解が早くなります。

- **コマンドラインの基本** (`cd`, `ls`, `cat`)
- **HTTP/REST の基本** (GET / POST と JSON)
- **Git の基本** (clone, branch)
- **ブラウザの開発者ツール** (F12 で開ける Network / Console タブ)

## 動作確認チェックリスト

ターミナルを開いて、次のコマンドがすべて **バージョン番号を表示** すれば準備完了です。

```bash
docker --version
node --version
npm --version
cargo --version
git --version
python3 --version
```

期待する出力例:

```
Docker version 25.0.x, build ...
v20.x.x
10.x.x
cargo 1.xx.x (...)
git version 2.x.x
Python 3.1x.x
```

`command not found` が出るツールは、上のセクションに戻って入れ直してください。

### ターミナルの設定 (macOS の zsh)

ハンズオンのコマンドには、`#` で始まるコメントの行が含まれています。macOS の標準のシェル (zsh) は、そのままでは貼り付けたコメントの行で `zsh: command not found: #` と表示します。次のコマンドで、コメントを無視する設定にしておきます (一度だけ実行します)。

```bash
echo 'setopt interactive_comments' >> ~/.zshrc
source ~/.zshrc
```

### Docker が動くか確認

```bash
docker run --rm hello-world
```

「Hello from Docker!」のメッセージが表示されれば成功です。

### 教材リポジトリを取得

ハンズオンの各ページは、教材リポジトリが `~/program/Blockchain_IoT_Marketplace` にある前提で書いています。次のとおり `~/program` の下に clone します。

```bash
mkdir -p ~/program && cd ~/program
git clone https://github.com/ertlnagoya/Blockchain_IoT_Marketplace.git
cd Blockchain_IoT_Marketplace
```

リポジトリサイズが大きいため、初回 clone には数分かかります。

## ここまでできていれば次に進める

- [ ] 上記 6 コマンドが全部バージョン番号を返す (Python は 3.11 以上)
- [ ] `docker run hello-world` が成功する
- [ ] `~/program/Blockchain_IoT_Marketplace` ディレクトリができている
- [ ] (Part 1 を進める人) MetaMask が拡張機能としてブラウザに表示されている
- [ ] (Part 1 の 1.4 (任意) と Part 2 の Stage A を試す人) スマホに MetaMask モバイルが入っている
- [ ] (Part 2 を進める人) スマホに iw3ip-wallet が入っている

すべてチェックできたら → [実機なしで一連を動かす (HA Demo Simulator)](../hands-on/ha-demo-simulator.md) に進みます。このページは最短起動のスタックを使わず、Docker Compose だけで動きます。そのあと [最短起動 (スタックを動かす)](quickstart.md) に進みます。1.2 で [Home Assistant のデータを取り込む (HA SSI Publisher)](../hands-on/ha-ssi-publisher.md) を選ぶ場合は、最短起動を 1.2 のあと (1.3 の前) に行います。

## OS 別の補足

### Windows

- **WSL2 + Docker Desktop** の組み合わせを推奨します。
- WSL の導入方法: <https://learn.microsoft.com/windows/wsl/>
- パスの区切りなどで問題が起きる場合は、WSL2 内でハンズオンの作業をしてください。

### macOS

- Apple Silicon (M1〜M4) でも基本動作します。一部コンテナの初回ビルドが Intel より遅いことがあります。

### Linux

- Docker daemon にアクセスする権限 (`docker` グループへの追加) が必要な場合があります。
- `sudo usermod -aG docker $USER && newgrp docker`

## うまくいかないとき

- ポートが競合している → [トラブルシュート](../operations/troubleshooting.md#port-conflicts) の「10. ポートが競合する」
- Docker のメモリ不足で落ちる → Docker Desktop のメモリを 6 GB 以上に
- それ以外 → [FAQ](../operations/faq.md) を確認

## このページで覚える用語

| 用語 | 短い意味 |
|---|---|
| **ターミナル** | 文字でコマンドを打つアプリ (macOS: Terminal、Windows: PowerShell / WSL) |
| **コンテナ** | アプリと実行環境をひとまとめにして動かす単位。Docker が動かす |
| **拡張機能** | ブラウザに追加できる小さなアプリ。MetaMask はこれ |

そのほかの用語は [環境構築](index.md#このハンズオンで使う用語のミニ辞書) のミニ辞書を参照してください。
