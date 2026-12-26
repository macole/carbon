# Carbon を Windows 11 で起動する手順

本家 [README.md](./README.md) / [README.ja.md](./README.ja.md) の Development 手順を、Windows 11 向けに整理したガイドです。

**開発 CLI（`crbn` / `setup.sh`）は POSIX 専用**です。ネイティブの PowerShell / cmd.exe ではサポートされません。  
**WSL2（Ubuntu）上での開発が必須**です。

フォーク利用時は、あらかじめ `origin`（自分のフォーク）と `upstream`（本家 `crbnos/carbon`）を設定しておくと、本家の更新取り込みが容易です。

---

## 開発方式

| 方式 | 可否 | 注意点 |
| --- | --- | --- |
| **WSL2 + Ubuntu（必須）** | サポート | リポジトリは Linux 側（`~/dev`）に置く。Cursor は Remote WSL で開く |
| Windows ネイティブ（PowerShell） | **非サポート** | `crbn` / `setup.sh` が動かない |
| Git Bash のみ | 公式 README 上は可 | 本ガイドでは WSL2 を推奨・前提とする |

以降はすべて **WSL（Ubuntu）ターミナル**、または Cursor の WSL 統合ターミナルで実行します。

---

## 1. 前提ソフトウェア（Windows 側）

| ソフトウェア | 用途 | 入手先 |
| --- | --- | --- |
| WSL2 + Ubuntu | 開発環境（必須） | 下記 §2 |
| Docker Desktop | worktree 単位のローカルスタック | https://docs.docker.com/desktop/setup/install/windows-install/ |
| Git for Windows | （任意）Windows 側の Git / GitHub Desktop 連携 | https://git-scm.com/download/win |
| Cursor | エディタ（Remote WSL で開く） | https://cursor.com/ |
| （任意）GitHub Desktop | GUI での clone / PR | https://desktop.github.com/ |

Node / pnpm は **WSL 内**に入れます（Windows 側への Node インストールは不要）。

### Windows で特に必要な設定

1. **Docker Desktop を起動したまま**にする（`crbn up` / `pnpm dev` に必須）
2. Docker Desktop → Settings → General → **Use the WSL 2 based engine** を ON
3. Docker Desktop → Settings → **Resources → WSL Integration** で、使うディストリ（例: Ubuntu）を **Enable**
4. リポジトリは **OneDrive 外**かつ **Linux ファイルシステム上**（`~/dev/...`）に置く

### インストール後の確認（Windows PowerShell）

```powershell
wsl --status
wsl -l -v
docker --version
```

---

## 2. WSL2 環境の構築

公式: https://learn.microsoft.com/windows/wsl/install  
設定: https://learn.microsoft.com/windows/wsl/wsl-config

### 2.1 前提条件

| 項目 | 内容 |
| --- | --- |
| OS | Windows 10 バージョン 2004 以降（ビルド 19041+）、または **Windows 11** |
| CPU | 仮想化（Intel VT-x / AMD-V）が有効 |
| 権限 | インストール時は **管理者の PowerShell** が必要 |

タスクマネージャー → パフォーマンス → CPU で **仮想化: 有効** を確認。無効なら BIOS/UEFI で VT-x / SVM を ON。

### 2.2 WSL と Ubuntu のインストール

**管理者の PowerShell** で:

```powershell
wsl --install
wsl --set-default-version 2
```

再起動後、Ubuntu を初回起動して UNIX ユーザー名とパスワードを設定します。

```powershell
wsl --update
wsl -l -v
```

`VERSION` が **2** であること。1 なら:

```powershell
wsl --set-version Ubuntu 2
wsl --set-default Ubuntu
```

### 2.3 `.wslconfig`（リソース上限）

`%UserProfile%\.wslconfig` を作成（無い場合）:

```powershell
notepad "$env:USERPROFILE\.wslconfig"
```

例:

```ini
[wsl2]
memory=8GB
processors=4
swap=2GB
localhostForwarding=true
```

反映:

```powershell
wsl --shutdown
```

> ファイル名が `.wslconfig.txt` になっていないか注意。

### 2.4 `wsl.conf`（任意）

Ubuntu 内:

```bash
sudo nano /etc/wsl.conf
```

```ini
[boot]
systemd=true

[interop]
appendWindowsPath=true
```

反映は Windows 側で `wsl --shutdown`。

### 2.5 Docker Desktop と WSL の連携

Ubuntu で確認:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

### 2.6 WSL 内の基本ツール

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl git ca-certificates
```

### 2.7 Node.js v22（nvm）と pnpm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.nvm/nvm.sh

nvm install 22
nvm use 22
node -v   # v22.x.x

corepack enable
corepack prepare pnpm@10.33.4 --activate
pnpm -v
```

`package.json` の `packageManager` が `pnpm@10.33.4` のため、Corepack でその版を使います。

### 2.8 リポジトリの置き場所（重要）

| パス例 | 評価 |
| --- | --- |
| `~/dev/carbon`（`/home/<user>/dev/carbon`） | **推奨** |
| `/mnt/c/Users/.../OneDrive/.../carbon` | **非推奨**（遅い・ロックしやすい） |

```bash
mkdir -p ~/dev
cd ~/dev
```

### 2.9 Cursor から WSL2 上のファイルを操作する

**Remote WSL で開く**のが正解です。`\\wsl$\...` / `\\wsl.localhost\...` を Windows ローカルフォルダとして開く方法は避けてください（遅い・Agent が Windows 側で動きやすい）。

#### 拡張機能

- 使う: Cursor の **`anysphere.remote-wsl`**
- 使わない: Microsoft の **`ms-vscode-remote.remote-wsl`**（両方あると接続が壊れやすい）

衝突時:

```powershell
cursor --uninstall-extension ms-vscode-remote.remote-wsl
wsl --shutdown
```

#### 開き方（推奨）

```bash
cd ~/dev/carbon
cursor .
```

`cursor` が無い場合:

```bash
export PATH="$PATH:/mnt/c/Users/<WindowsUser>/AppData/Local/Programs/cursor/resources/app/bin"
cursor .
```

または Cursor で `Ctrl+Shift+P` → **`WSL: Connect to WSL`** → `/home/<user>/dev/carbon` を Open Folder。

#### 確認

- 左下に **`WSL: Ubuntu`**
- 統合ターミナルが Linux プロンプト
- `pwd` / `node -v` / `docker ps` が WSL 内で通る

Biome などの拡張は、接続後に **Install in WSL** で入れてください。

#### やってはいけないこと

- エクスプローラーの `\\wsl$\...` をそのままワークスペースにする
- Recents の `file://wsl.localhost/...` を開き直す
- `/mnt/c/...` にリポジトリを置いて編集する

| 症状 | 対処 |
| --- | --- |
| Opening remote… で止まる | Microsoft Remote-WSL を削除 → `wsl --shutdown` → Cursor 再起動 |
| 左下に `WSL:` が無い | UNC 開き。`cursor .` で開き直す |
| Agent が `C:\home\...` になる | 同上 |
| 接続失敗が続く | WSL 内で `rm -rf ~/.cursor-server` → `wsl --shutdown` → 再接続 |

### 2.10 Git（WSL 内）

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.autocrlf input

ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
# → GitHub → Settings → SSH and GPG keys
```

### 2.11 WSL 構築チェックリスト

- [ ] BIOS で仮想化が有効
- [ ] `wsl -l -v` で Ubuntu が VERSION **2**
- [ ] （任意）`.wslconfig` 調整済み
- [ ] Docker Desktop の WSL Integration で Ubuntu が Enable
- [ ] WSL 内で `docker run --rm hello-world` 成功
- [ ] WSL 内で `node -v` が v22、`pnpm -v` が通る
- [ ] 作業ディレクトリが `~/dev`
- [ ] Cursor が Remote WSL（左下 `WSL: Ubuntu`）

---

## 3. リポジトリの取得

```bash
cd ~/dev
git clone https://github.com/crbnos/carbon.git
cd carbon
```

フォーク済みの場合:

```bash
cd ~/dev
git clone https://github.com/<あなたのアカウント>/carbon.git
cd carbon
git remote add upstream https://github.com/crbnos/carbon.git
```

本家の取り込み例:

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

AGPL のため、プライベートリポジトリにする場合は商用ライセンスが必要です（https://carbon.ms/sales）。

---

## 4. 依存関係と `crbn` のセットアップ

```bash
cd ~/dev/carbon
nvm use          # Node v22
corepack enable
pnpm install
./setup.sh
source ~/.bashrc   # または新しいシェルを開く
crbn               # コマンド一覧が出れば OK
```

`setup.sh` は `crbn` を PATH に載せ、`crbn checkout` がカレントディレクトリを変えられるシェル関数を入れます。

### 任意: `assembler`（3D ジオメトリ）

ERP / MES だけなら不要です。`/convert` / `/plan` が必要なときだけ。

Linux（WSL）の依存例:

```bash
sudo apt install -y cmake ninja-build libfcl-dev libccd-dev libeigen3-dev liboctomap-dev
# Draco 等は環境に応じて追加。詳細は README の assembler 節
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
./apps/assembler/scripts/build-occt.sh   # 初回 15–30 分程度
cargo build --release -p assembler
```

---

## 5. 環境変数（`.env`）

```bash
cp ./.env.example ./.env
```

**本物のシークレットは `.env` にだけ**置きます。  
`crbn up` が生成する `.env.local`（URL・ポート・JWT・anon/service キー・`REDIS_URL` など）は手編集せず、コミットもしません。

### 5.1 必須に近い外部サービス

| サービス | 主な変数 | 備考 |
| --- | --- | --- |
| [Posthog](https://us.posthog.com/signup) | `POSTHOG_API_HOST`, `POSTHOG_PROJECT_PUBLIC_KEY` | 分析（外すことも可） |
| [Stripe](https://dashboard.stripe.com/login) | `STRIPE_SECRET_KEY` | 課金テストキー可 |
| [Resend](https://resend.com) | `RESEND_API_KEY`, `RESEND_DOMAIN` | メールログイン時。ローカルはバイパス可 |

ローカル Redis / Supabase / Inngest は **`crbn up` がコンテナで起動**するため、別途 Upstash や Trigger.dev の設定は不要です。

### 5.2 Google サインイン（任意）

[Supabase の Google 認証手順](https://supabase.com/docs/guides/auth/social-login/auth-google) に従い:

- Authorized JavaScript origins: `https://api.carbon.dev`
- Authorized redirect URIs: `https://api.carbon.dev/auth/v1/callback`

```bash
SUPABASE_AUTH_EXTERNAL_GOOGLE_CLIENT_ID="******.apps.googleusercontent.com"
SUPABASE_AUTH_EXTERNAL_GOOGLE_CLIENT_SECRET="GOCSPX-****************"
```

安定エイリアス `https://api.carbon.dev` は、OAuth コールバック用に現在 `up` 中の worktree に登録されます。日常の API 通信は `https://<worktree>.api.dev` 側です。

### 5.3 ローカルログイン（設定ほぼ不要）

`crbn up` が `test@carbon.ms` をシードし、`.env.local` に `DEV_BYPASS_EMAIL=test@carbon.ms` を書きます。

1. ERP のログイン URL を開く
2. `test@carbon.ms` を入力
3. **Sign in with Email**

マジックリンク不要でダッシュボードに入れます。自分のメールで入る場合は Resend 設定後、`https://<worktree>.mail.dev` でメールを確認します。

---

## 6. アプリの起動

Docker Desktop が起動している状態で:

```bash
pnpm dev
# または
crbn up
```

ピッカーで ERP / MES（または両方）を選びます。健全になるとサマリーに URL が出ます。

| サーフェス | URL の例 |
| --- | --- |
| ERP | `https://<worktree>.erp.dev` |
| MES | `https://<worktree>.mes.dev` |
| Supabase API | `https://<worktree>.api.dev` |
| Supabase Studio | `https://<worktree>.studio.dev` |
| Inngest | `https://<worktree>.inngest.dev` |
| Mail（Inbucket） | `https://<worktree>.mail.dev` |
| Postgres | `postgresql://postgres:postgres@localhost:<PORT_DB>/postgres` |

メインチェックアウトでは多くの場合 `https://erp.dev` などになります。ポートの正は:

```bash
crbn status
```

Academy / Starter（スタック外）:

```bash
pnpm dev:academy
pnpm dev:starter
```

Windows 側ブラウザから `https://erp.dev` 等にアクセスできます（portless がローカル証明書付きで `:443` を扱います。初回 `crbn up` でインストール）。

---

## 7. よく使うコマンド

```bash
crbn up                 # スタック + 選択アプリ起動
crbn up --no-migrate    # マイグレーション省略で再起動
crbn down               # 停止（ボリューム保持）
crbn reset              # ボリューム破棄してクリーンにやり直す
crbn status             # URL / ポート一覧
crbn checkout <branch>  # worktree に移動（無ければ作成）
crbn copy               # メインから .env を再同期

pnpm db:migrate:new <name>
pnpm db:function:new <name>
pnpm db:types
pnpm generate:swagger
pnpm --filter @carbon/react test
```

本番 DB スナップショットの復元は `./scripts/restore-database.sh`（詳細は README.ja.md）。

---

## 8. トラブルシューティング

### WSL / Docker / Cursor

| 症状 | 対処 |
| --- | --- |
| `docker: command not found` | Docker Desktop の WSL Integration を Enable |
| `Cannot connect to the Docker daemon` | Docker Desktop を起動 / Apply & Restart |
| `wsl -l -v` が VERSION 1 | `wsl --set-version Ubuntu 2` |
| WSL が極端に遅い | リポジトリを `/mnt/c/...` から `~/dev/...` へ |
| メモリ不足 | `.wslconfig` で `memory` を調整 → `wsl --shutdown` |
| Cursor が WSL に繋がらない | §2.9（拡張の衝突・UNC 開き直し） |
| `crbn: command not found` | `./setup.sh` → `source ~/.bashrc` |
| `pnpm: command not found` | `corepack enable` |
| Node バージョン不一致 | `nvm use`（v22） |
| `portless: exec: node: not found`（`crbn up` / sudo 時） | nvm の `node` が sudo から見えない。下記「portless と nvm」を参照 |
| 古い手順の `npm run db:start` / `db:build` | **削除済み**。`crbn up` / `crbn reset` を使う |
| Trigger.dev / Upstash / Novu の記述 | **現行スタックでは不要**（Inngest + ローカル Redis） |

### portless と nvm（`exec: node: not found`）

`crbn up` が portless を `sudo` で起動するとき、nvm で入れた `node` が PATH に無く失敗することがあります。

**今すぐ動かす（推奨）:**

```bash
# 対話シェルで node が見える状態で実行
nvm use 22
sudo ln -sf "$(which node)" /usr/local/bin/node

# 手動で proxy を起こしてから再実行
sudo env "PATH=$PATH" HOME="$HOME" portless proxy stop
sudo env "PATH=$PATH" HOME="$HOME" portless proxy start --tld dev
sudo env "PATH=$PATH" HOME="$HOME" portless trust

crbn up
```

nvm の Node 版を変えたら、シンボリックリンクを作り直してください。

### OneDrive / `.git` ロック

リポジトリを OneDrive 配下や `/mnt/c/...` に置かない。必ず `~/dev/carbon`。

---

## 9. 最小手順チェックリスト

- [ ] WSL2 Ubuntu + Docker Desktop（WSL Integration）
- [ ] WSL 内: Node 22 + Corepack/pnpm + git + docker
- [ ] `~/dev/carbon` に clone
- [ ] Cursor で Remote WSL 接続（左下 `WSL: Ubuntu`）
- [ ] `pnpm install` → `./setup.sh` → `source ~/.bashrc`
- [ ] `cp .env.example .env` と必要なシークレット
- [ ] `pnpm dev`（または `crbn up`）
- [ ] `test@carbon.ms` でログイン

より詳細な説明・移行メモ（Trigger.dev → Inngest など）は [README.ja.md](./README.ja.md) を参照してください。
