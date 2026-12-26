<p align="center">
   <a href="https://carbon.ms">
      <img width="auto" height="100" alt="Carbon Logo" src="https://github.com/user-attachments/assets/177634ca-5c37-43e2-8d55-1b9f490866d5" />
   </a>
</p>

<p align="center">
    製造業向けのオープンコア
    <br />
    <br />
    <a href="https://discord.gg/yGUJWhNqzy">Discord</a>
    ·
    <a href="https://carbon.ms">Website</a>
    ·
    <a href="https://docs.carbon.ms">Documentation</a>
  </p>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Typescript-1a67f3?style=for-the-badge&logo=react&logoColor=white" alt="Typescript" />
  <img src="https://img.shields.io/badge/React-23272F?style=for-the-badge&logo=react&logoColor=white" alt="React" />
</p>

![ERP Screenshot](https://github.com/user-attachments/assets/2e09b891-d5e2-4f68-b924-a1c8ea42d24d)

![MES Screenshot](https://github.com/user-attachments/assets/b04f3644-91aa-4f74-af8d-6f3e12116a6b)

## 世界にまた新しい ERP が必要か？

私たちは、市販のソリューションでエンドツーエンドの製造システムを長年構築した末に Carbon を作りました。そこで気づいたのは次の点です。

- モダンで API ファーストなツールが存在しなかった
- ベンダーロックインが強すぎる
- 各社が独自であるため「完璧な ERP」は存在しない

これらの問題を解決するために Carbon を作りました ☝️

## アーキテクチャ

Carbon は、API を通じて独自アプリを構築し、プラットフォームを拡張しやすく設計されています。始め方の例は [examples](https://github.com/crbnos/carbon/blob/main/examples) フォルダにあります。

![Carbon Functionality](https://github.com/user-attachments/assets/d73b3297-afb4-4bd4-a381-61b31a78aa38)

![Carbon Architecture](https://github.com/user-attachments/assets/e5532a5f-609c-4404-8706-aa9bd59e180b)

機能:

- [x] ERP
- [x] MES
- [x] QMS
- [x] カスタムフィールド
- [x] ネストされた BoM
- [x] トレーサビリティ
- [x] MRP
- [x] コンフィギュレータ
- [x] MCP Client/Server
- [x] API
- [x] Webhooks
- [x] 会計
- [ ] キャパシティプランニング
- [ ] シミュレーション
- [ ] [全体ロードマップ](https://github.com/orgs/crbnos/projects/1/views/1)

技術的なハイライト:

- [x] アプリ横断の統一認証・権限
- [x] フルスタックの型安全（Database → UI）
- [x] リアルタイムなデータベース購読
- [x] 属性ベースのアクセス制御（ABAC）
- [x] ロールベースのアクセス制御（Customer, Supplier, Employee）
- [x] 行レベルセキュリティ（RLS）
- [x] 組み合わせ可能なユーザーグループ
- [x] オペレーションの依存グラフ
- [x] サードパーティ連携

## 技術スタック

- [React Router](https://reactrouter.com) – フレームワーク
- [Typescript](https://www.typescriptlang.org/) – 言語
- [Tailwind](https://tailwindcss.com) – スタイリング
- [Radix UI](https://radix-ui.com) - 振る舞い
- [Supabase](https://supabase.com) - データベース
- [Supabase](https://supabase.com) – 認証
- [Redis](https://redis.io) - キャッシュ
- [Inngest](https://inngest.com) - ジョブ
- [Resend](https://resend.com) – メール
- [Lingui](https://lingui.dev) - i18n
- [Vercel](https://vercel.com) – ホスティング
- [Stripe](https://stripe.com) - 課金
- [Rust](https://www.rust-lang.org) – ジオメトリサービス（FCL 衝突判定 + OpenCASCADE CAD）


## コードベース

このモノレポは、Turborepo の慣習に従い、パッケージを次の 2 フォルダに分けています。

1. `/apps` — アプリケーション
2. `/packages` — 共有コード

### `/apps`

| パッケージ名 | 説明     | 起動方法                                          |
| ------------ | --------------- | --------------------------------------------------- |
| `erp`        | ERP アプリケーション | `pnpm dev`（`crbn up` のピッカーでスタック + ERP を起動） |
| `mes`        | MES             | `pnpm dev`（ピッカーで MES、または両方を選択）          |
| `academy`    | Academy         | `pnpm dev:academy`                                  |
| `starter`    | Starter         | `pnpm dev:starter`                                  |
| `assembler`  | ジオメトリサービス（Rust）: STEP → GLB + アセンブリ動作計画 | `crbn up` が起動（リリースバイナリが必要 — [インストール](#インストール) 参照） |

`pnpm dev` は worktree 単位の開発 CLI（`crbn up`）を実行します。ERP と MES は第一級で、CLI が Docker スタックの起動、マイグレーション適用、型 / swagger の再生成、選択したアプリの portless 背後での起動まで行います。`assembler` のジオメトリサービスは、リリースバイナリがある場合に起動されます。Academy と Starter は独立した Turborepo エントリです。

### `/packages`

| パッケージ名        | 説明                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| `@carbon/database`  | データベーススキーマ、マイグレーション、型                                      |
| `@carbon/documents` | トランザクション PDF とメールテンプレート                                     |
| `@carbon/ee`        | 連携の定義と設定                                 |
| `@carbon/config`    | アプリ・パッケージ横断の共有設定（vitest, tsconfig, tailwind） |
| `@carbon/jobs`      | バックグラウンドジョブとワーカー                                                |
| `@carbon/logger`    | アプリ横断で使う共有ロガー                                             |
| `@carbon/react`     | 共有の Web UI コンポーネント                                             |
| `@carbon/kv`        | Redis キャッシュクライアント                                                         |
| `@carbon/lib`       | サードパーティクライアントライブラリ（slack, resend）                               |
| `@carbon/stripe`    | Stripe 連携                                                         |
| `@carbon/utils`     | アプリ・パッケージ横断の共有ユーティリティ関数                     |

## 開発

### セットアップ

1. リポジトリを公開 GitHub リポジトリにクローンします（または https://github.com/crbnos/carbon/fork をフォーク）。リポジトリをプライベートにする場合は、AGPL に準拠するため [商用ライセンスを取得](https://carbon.ms/sales) してください。

   ```sh
   git clone https://github.com/crbnos/carbon.git
   ```

2. プロジェクトフォルダへ移動します

   ```sh
   cd carbon
   ```

ローカル開発で Docker を使うため、システムに [Docker がインストールされている](https://docs.docker.com/desktop/install/mac-install/) ことを確認してください。

あわせて、次の外部サービスを設定する必要があります。

| サービス | 用途                    | URL                                                            |
| ------- | -------------------------- | -------------------------------------------------------------- |
| Posthog | プロダクト分析プラットフォーム | [https://us.posthog.com/signup](https://us.posthog.com/signup) |
| Stripe | 決済サービス | [https://dashboard.stripe.com/login](https://dashboard.stripe.com/login) |
| Resend | メールサービス | [https://resend.com](https://resend.com) |

Posthog には無料枠があり、ローカル開発には十分です。セルフホストで Posthog を使いたくない場合は、分析を外すことも比較的簡単です。

> Windows での手順は [windows_setup.md](./windows_setup.md) も参照してください（**WSL2 必須**。`crbn` / `setup.sh` は POSIX 専用です）。

### インストール

まずリポジトリの依存関係をダウンロードして初期化します。

このリポジトリのパッケージマネージャは **pnpm** です。Corepack を有効にすると、`package.json` の `packageManager` で固定された正しい pnpm 版が自動で使われます。

```bash
$ corepack enable    # 初回のみ: packageManager フィールドの pnpm shim を有効化
```

その後、依存関係をインストールします。

```bash
$ nvm use            # Node v22 を使用
$ pnpm install       # 依存関係をインストール
```

#### 任意: `assembler` ジオメトリサービス

`assembler` は C++ の FCL と OpenCASCADE 上に載る Rust サービス（STEP → GLB + アセンブリ動作計画）です。ERP / MES は無くても動きます。3D の `/convert` と `/plan` が必要なときだけセットアップしてください。

1. **ツールチェーン + ネイティブビルド依存**（macOS）:

   ```bash
   $ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   # 未導入なら Rust
   $ brew install fcl cmake ninja draco                               # 衝突判定ライブラリ（+ libccd/eigen/octomap）、ビルドツール、Draco
   ```

   Linux ではパッケージマネージャから同等のものを入れます: `libfcl-dev libccd-dev libeigen3-dev liboctomap-dev libdraco-dev cmake ninja-build` に加え C/C++ ツールチェーン。

   `./setup.sh` は macOS で Draco をすでに入れます。Homebrew の keg（arm64 では `/opt/homebrew/opt/draco`）以外にある場合は、`DRACO_PREFIX=/path/to/draco cargo build` で `draco-bridge` のビルド先を指定します。

2. **OCCT を一度ビルド** — パッチ済み静的 OpenCASCADE を `~/.cache/carbon-occt` にキャッシュします。遅い（約 15–30 分）ですがマシンごとに一度でよく、キャッシュ後の再実行は実質ノーオペです。

   ```bash
   $ ./apps/assembler/scripts/build-occt.sh
   ```

3. **サービスをビルド** — OCCT キャッシュ後は数秒（`build.rs` が自動検出）:

   ```bash
   $ cargo build --release -p assembler
   ```

`crbn up` はバイナリがあるときに起動します。起動確認は `curl -sf "$ASSEMBLER_SERVICE_URL/health"`（URL は worktree の `.env.local`）か、`crbn up` 出力の `asm |` 行を見てください。バイナリが無くてもスタックの残りは動きます — 使えないのは `/convert` と `/plan` だけです。

開発スタック（Postgres, GoTrue, Kong, Storage, Inngest, Inbucket, Studio, Realtime）は後で `crbn up` が起動します — 下記 [ローカル開発 CLI（`crbn`）](#ローカル開発-clicrbn) を参照。別途「データベースを起動する」手順はありません。

### ローカル開発 CLI（`crbn`）

[![](https://cdn.loom.com/sessions/thumbnails/690e6a4ec1c24216b56a22aa2667ba51-ee9275cabb59a0aa-full-play.gif#t=0.1)](https://www.loom.com/embed/690e6a4ec1c24216b56a22aa2667ba51)

`crbn` は `packages/dev/bin/crbn` にある小さな CLI で、次の 2 つを包みます。

- **Git worktree** — 機能ブランチごとに別チェックアウトディレクトリを持てるので、stash なしでブランチ切り替えできます。
- **worktree 単位の docker compose スタック** — 各 worktree に動的ポート上の Postgres / Supabase サービスが付き、`carbon-<slug>` の compose プロジェクトで隔離されます。ルーティングは [portless](https://github.com/portless-dev/portless)（ローカル信頼証明書付きで `:443` 上の `*.dev` ホスト名を扱う HTTPS リバースプロキシ — 初回 `crbn up` で自動インストール）が担当します。

> **Windows 利用者:** 開発 CLI（`crbn`, `setup.sh`）は POSIX 専用で、**WSL または Git Bash** を前提とします。ネイティブの cmd.exe / PowerShell はサポートされません。WSL / Git Bash 上では、標準フロー（`./setup.sh`, `pnpm dev`, `crbn checkout …`）は macOS / Linux と同じです。

一度 `setup.sh` を実行して `crbn` を `$PATH` に載せ、シェル関数も入れます（`crbn checkout` が cwd を変えられるようにするため）:

```bash
$ ./setup.sh                   # ~/.zshrc または ~/.bashrc に sentinel ブロックを書き込む
$ source ~/.bashrc             # または新しいシェルを開く（zsh なら ~/.zshrc）
$ crbn                         # コマンド一覧を表示
```

よく使う流れ:

```bash
$ crbn checkout sid/cool-thing       # worktree に cd（無ければ作成、
                                     # 必要なら origin から自動 fetch）
$ crbn checkout -b feat/new-thing    # origin/main から新ブランチ + worktree
$ crbn checkout sid/cool-thing --up  # …その中でスタックも起動
$ crbn checkout 760                  # GitHub PR #760 を `pr-760`
                                     # ブランチ + worktree に取得（フォーク PR も可）
$ crbn copy                          # メインチェックアウトから .env を再同期
$ crbn up | down | reset | status    # worktree 単位の compose スタック
$ crbn new | list | remove           # 対話的な worktree 管理
```

`crbn up` のフラグ:

- `--no-migrate` — `supabase migration up` をスキップ（スキーマが既に最新で、コンテナだけ素早く再起動したいとき）
- `--no-regen` — `packages/database/src/types.ts` と `swagger-docs-schema.ts` の再生成をスキップ（`--no-migrate` 時は自動スキップ。スキーマ変更が無いなら型ずれも無いため）

`crbn copy` が同期するファイルは `package.json#crbn.copy` に列挙されています（既定は `[".env"]`）。rc ブロックを外すには: `./setup.sh --uninstall`。

`.env` ファイルを作成し、`.env.example` の内容をコピーします。

```bash
$ cp ./.env.example ./.env
```

1. **ソーシャルサインイン**: サインインには次のいずれか一方の設定が必要です。

- メール: Resend API キーが必要（後述で設定）
- Google サインイン: Google auth クライアントと次の変数が必要。[セットアップ手順は Supabase ドキュメントを参照](https://supabase.com/docs/guides/auth/social-login/auth-google):
  - `Authorized JavaScript origins` を `https://api.carbon.dev` に設定
  - `Authorized redirect URIs` を `https://api.carbon.dev/auth/v1/callback` に設定
  - **見える 2 種類の API URL について:** 各 worktree にはアプリ通信用のスコープ付き Supabase URL（`https://<worktree>.api.dev`）があり、**あわせて** 現在 `up` 中の worktree に登録される安定エイリアス `https://api.carbon.dev` が 1 つあります。安定エイリアスは OAuth コールバック用の登録 redirect URI を 1 つにするためだけに存在し、Google Console の 1 エントリですべての worktree をカバーします。日常のアプリ通信は worktree スコープ URL、OAuth コールバックだけが安定エイリアスに行きます。
- 環境変数は次のように設定します。
  - `SUPABASE_AUTH_EXTERNAL_GOOGLE_CLIENT_ID="******.apps.googleusercontent.com"`
  - `SUPABASE_AUTH_EXTERNAL_GOOGLE_CLIENT_SECRET="GOCSPX-****************"`

2. **Supabase**: バックエンドサービスは worktree 単位の docker スタック内で動きます — `crbn up` が起動し、必要な値をすべて `.env.local` に自動書き込みします。

- `SUPABASE_URL` — portless エイリアス（例: `https://local-dev.api.dev`）
- `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` — ランダムな `SUPABASE_JWT_SECRET` から worktree ごとに発行
- `SUPABASE_DB_URL` — 動的ポート上の直接 Postgres URL

`.env.local` は生成物です。コミットしたり、`crbn up` が書いた値を手で直したりしないでください（起動のたびに再導出されます）。本物のシークレット（OAuth クライアント ID、Stripe キー、Resend）は `.env` だけに置きます。

いつでも `crbn status` で、生きているポート割り当てと portless が配信している URL を確認できます。

3. **Redis**（キャッシュ）: ローカル開発では設定不要 — `crbn up` が共有 Redis コンテナを起動し、`REDIS_URL` を `.env.local` に自動書き込みします（worktree ごとに論理 Redis DB）。セルフホスト本番では、本番環境の `REDIS_URL` に任意の Redis 互換エンドポイント（Upstash、AWS ElastiCache など）を設定します。

4. **Posthog**（分析）: Posthog で [https://[region].posthog.com/project/[project-id]/settings/project-details](https://[region].posthog.com/project/[project-id]/settings/project-details) を開き、Project ID と Project API key を取得します。

- `POSTHOG_API_HOST=[https://[region].posthog.com]`
- `POSTHOG_PROJECT_PUBLIC_KEY=[Project API Key starting 'phc*']`

5. **Stripe**（決済） - [Stripe アカウントを作成](https://dashboard.stripe.com/login) し、Stripe の `Settings > Developers` から `STRIPE_SECRET_KEY` を追加します。

- `STRIPE_SECRET_KEY="sk_test_*************"`

6. **Resend**（メール） - [Resend アカウントを作成](https://resend.com) して設定します。

- `RESEND_API_KEY="re_**********"`
- `RESEND_DOMAIN="carbon.ms"`（または自身のドメイン。末尾のスラッシュやプロトコルは付けない）
- `RESEND_AUDIENCE_ID="*****"`（任意 — `packages/jobs` での連絡先管理に必要）

Resend はトランザクションメール（ユーザー招待、メール確認、オンボーディング）に使います。3 つの変数はいずれも `packages/auth/src/config/env.ts` に定義されています。

最後に、スタックとアプリを起動します。

```bash
$ pnpm dev                # `crbn up` と同等 — ピッカーで ERP / MES を選択
```

`crbn up` はスタックが健全になると、生きている URL のサマリーボックスを表示します。既定の見た目は次のとおりです。

| サーフェス         | URL                                                            |
| --------------- | -------------------------------------------------------------- |
| ERP             | `https://<worktree>.erp.dev`                                   |
| MES             | `https://<worktree>.mes.dev`                                   |
| Supabase API    | `https://<worktree>.api.dev`                                   |
| Supabase Studio | `https://<worktree>.studio.dev`                                |
| Inngest         | `https://<worktree>.inngest.dev`                               |
| Mail（Inbucket） | `https://<worktree>.mail.dev`                                  |
| Postgres        | `postgresql://postgres:postgres@localhost:<PORT_DB>/postgres`  |

`<worktree>` はブランチ名から導出されます（例: `sid-local-dev` → `local-dev`）。メインチェックアウトは接頭辞を落とし、`erp.dev`、`mes.dev` などを使います。生 TCP サービスのポート（Postgres、Inbucket、Inngest）は worktree ごとに動的です — 正は `crbn status` です。

Academy と Starter は従来どおり `pnpm dev:academy` / `pnpm dev:starter` で localhost ポート上に起動します（worktree 単位スタックには含まれません）。

### ログイン

ローカル開発では、メールや OAuth の設定は不要です。`crbn up` がスモークテストユーザー（`test@carbon.ms`）をシードし、`.env.local` に `DEV_BYPASS_EMAIL=test@carbon.ms` を書き込みます。このバイパスメールが設定されていると、そのアドレスでのサインインはマジックリンクをスキップして ERP に直接入ります。

1. `crbn up` サマリーの URL で ERP を開く（例: `https://<worktree>.erp.dev/login`）。
2. メール欄に `test@carbon.ms` と入力する。
3. **Sign in with Email** をクリックする。

認証済みダッシュボード（`/x`）に着きます — 受信箱の確認は不要です。同じセッション Cookie が MES（`https://<worktree>.mes.dev`）でも使えます。

> バイパスは `DEV_BYPASS_EMAIL` の完全一致アドレスかつそのユーザーが有効なときだけ適用されます — 開発用の便宜で、本番にはありません。他のメールは通常のマジックリンク / 確認フローに戻ります（Resend の設定が必要）。自分のアカウントで入る場合はマジックリンクを使い、ローカルのメールキャッチャー `https://<worktree>.mail.dev` で読んでください。

### コードフォーマット

このプロジェクトはコードフォーマットとリントに [Biome](https://biomejs.dev/) を使います。VS Code / Cursor で保存時に自動フォーマットするには:

1. [Biome VS Code 拡張機能](https://marketplace.visualstudio.com/items?itemName=biomejs.biome) をインストールする（WSL 接続中なら **Install in WSL**）

2. 設定（`.vscode/settings.json` またはグローバル設定）に次を追加する:

```json
"editor.codeActionsOnSave": {
  "source.organizeImports.biome": "explicit",
  "source.fixAll.biome": "explicit"
},
"editor.defaultFormatter": "biomejs.biome"
```

### コマンド

Edge Function を追加する

```bash
$ pnpm run db:function:new <name>
```

データベースマイグレーションを追加する

```bash
$ pnpm run db:migrate:new <name>
```

AI エージェントを追加する

```bash
$ pnpm run agent:new <name>
```

AI ツールを追加する

```bash
$ pnpm run tool:new <name>
```

スタックを停止する（ボリュームは保持 — データは残る）:

```bash
$ crbn down
```

スタックを消してクリーンにやり直す（この worktree の Postgres ボリューム破棄 + Redis DB フラッシュ）:

```bash
$ crbn reset
```

型や swagger スキーマを手動再生成する（通常はマイグレーション適用後に `crbn up` が行う）:

```bash
$ pnpm db:types          # → packages/database/src/types.ts + functions/lib/types.ts
$ pnpm generate:swagger  # → packages/database/src/swagger-docs-schema.ts
```

単一ワークスペースに対してコマンドを実行するには `pnpm --filter` を使います。

```bash
$ pnpm --filter @carbon/react test
```

本番データベースのスナップショットをローカルに復元するには、`scripts/restore-database.sh` を使います。平文 `.backup` とカスタム形式 `.dump` の両方に対応し、public スキーマの drop / rebuild、内部シーケンスの整合、ストレージメタデータのリセットまで行います。

1. 本番 Supabase プロジェクトからバックアップをエクスポートする（`pg_dump` または Supabase Dashboard → Database → Backups）。
2. **マイグレーションを適用せずに** スタックを起動し、ダンプのスキーマ状態と競合しないようにする:
   ```bash
   $ crbn up --no-migrate
   ```
3. worktree ルートから復元スクリプトを実行し、バックアップファイルのパスを渡す:
   ```bash
   $ ./scripts/restore-database.sh /path/to/db_cluster.backup
   # …または .dump アーカイブの場合:
   $ ./scripts/restore-database.sh /path/to/postgres_YYYYMMDD.dump
   ```
   ローカルで管理者アクセスも欲しい場合は、本番メールを `ADMIN_EMAIL` に設定します。スクリプトは所属会社すべてで Admin に昇格し、ローカルパスワードをリセットします:
   ```bash
   $ ADMIN_EMAIL=you@example.com ./scripts/restore-database.sh /path/to/backup.backup
   # 任意: ローカルパスワードを指定（既定: localpass）
   $ ADMIN_EMAIL=you@example.com ADMIN_PASSWORD=mypass ./scripts/restore-database.sh /path/to/backup.backup
   ```
   > **注意:** メールアドレスはスクラブされません — 本番の実アドレスがローカル DB に残ります。メール送信フローを試す前に、ローカル送信を無効化するかサンドボックス（例: Mailpit / Inbucket）向けにしてください。

4. 復元後のスキーマに合わせて型を再生成する:
   ```bash
   $ pnpm db:types
   ```

## API

API ドキュメントは ERP アプリ内の `${ERP}/x/api/js/intro` にあります。データベースの変更に基づいて自動生成されます。

API の使い方は 2 通りあります。

1. 別のコードベースから Supabase クライアントライブラリを使う場合:

- [Javascript](https://supabase.com/docs/reference/javascript/introduction)
- [Flutter](https://supabase.com/docs/reference/dart/introduction)
- [Python](https://supabase.com/docs/reference/python/introduction)
- [C#](https://supabase.com/docs/reference/csharp/introduction)
- [Swift](https://supabase.com/docs/reference/swift/introduction)
- [Kotlin](https://supabase.com/docs/reference/kotlin/introduction)

2. このコードベース内でパッケージを使う場合。

### 別のコードベースから

まず、必要な認証情報を環境変数に設定します。次の例では:

1. ERP の設定画面で API キーを生成し、`CARBON_API_KEY` に設定する
2. 呼び出す Supabase URL を取得する（ローカルホスト時は `.env` / `.env.local` の `SUPABASE_URL`）。これを `CARBON_API_URL` に設定する
3. `SUPABASE_ANON_KEY`（例: `.env.local` から）を取得し、`CARBON_PUBLIC_KEY` に設定する

セルフホストの場合は、公開キーの代わりに Supabase のサービスキーを使ってルートアクセスすることもできます。その場合は `carbon-key` ヘッダーは不要です。

```ts
import { Database } from "@carbon/database";
import { createClient } from "@supabase/supabase-js";

const apiKey = process.env.CARBON_API_KEY;
const apiUrl = process.env.CARBON_API_URL;
const publicKey = process.env.CARBON_PUBLIC_KEY;

const carbon = createClient<Database>(apiUrl, publicKey, {
  global: {
    headers: {
      "carbon-key": apiKey,
    },
  },
});

// API キーに紐づく会社の item を返す
const { data, error } = await carbon.from("item").select("*");
```

### モノレポ内から

```tsx
import { getCarbonServiceRole } from "@carbon/auth/client.server";
const carbon = getCarbonServiceRole();

// 全会社の item を返す
const { data, error } = await carbon.from("item").select("*");

// 特定会社の item を返す
const companyId = "xyz";
const { data, error } = await carbon
  .from("item")
  .select("*")
  .eq("companyId", companyId);
```


## 移行メモ

### Trigger.dev から Inngest へ

バックグラウンドジョブは [Trigger.dev](https://trigger.dev) から [Inngest](https://inngest.com) に移行済みです。主な変更:

- **ジョブ定義** は `packages/jobs/trigger/` から `packages/jobs/src/inngest/functions/` へ移動
- **アプリコードからの起動** は `@trigger.dev/sdk` の `tasks.trigger()` ではなく `@carbon/jobs` の `trigger()` / `batchTrigger()` を使用
- **Inngest 開発サーバー** は `npx inngest-cli@latest dev -u http://localhost:3000/api/inngest` で起動
- **環境変数**: `TRIGGER_SECRET_KEY`、`TRIGGER_API_URL`、`TRIGGER_PROJECT_ID` は不要。代わりに `INNGEST_EVENT_KEY` と `INNGEST_SIGNING_KEY` を設定（ローカル開発では不要）

### Upstash からローカル Redis へ

キャッシュ層（`@carbon/kv`）は Upstash に依存しなくなりました。標準の Redis を使います。`REDIS_URL` 環境変数はそのまま使えますが、任意の Redis 互換サーバー（ローカル Docker コンテナ含む）を指定できます。

### Supabase CLI から docker compose（`crbn`）へ

ローカル開発はもう `supabase start` / `supabase stop` に依存しません。バックエンド一式（Postgres 15, GoTrue, Kong, Storage, Realtime, Studio, Inngest, Inbucket, edge-runtime）は `packages/dev/docker/docker-compose.dev.yml` から、worktree 単位の compose プロジェクト（`carbon-<slug>`）として `crbn up` / `down` / `reset` で管理されます。ポートは worktree ごとに動的割り当てされるので、複数ブランチを並列実行できます。主な変更:

- `pnpm db:start` / `db:stop` / `db:kill` / `db:build` は削除 — `crbn up` / `down` / `reset` を使う
- `.env.local` は `crbn up` が生成（worktree 固有の URL、ポート、JWT secret、anon / service キー）。本物のシークレットは `.env` に置く
- `pnpm db:migrate` は `supabase migration up --db-url $SUPABASE_DB_URL` を実行。`SUPABASE_DB_URL` が無いときは CLI のリンク済みプロジェクトモードにフォールバック
- `pnpm db:types` は `$SUPABASE_DB_URL` から直接型を生成（`supabase gen types --local` は使わない）
