# 09. ローカル開発

根拠: [`README.md`](../README.md) の Local Development、[`windows_setup.md`](../windows_setup.md)、`packages/dev/AGENTS.md`

## 前提

- Docker
- Node.js 26.14.0 以上（`.nvmrc`）
- pnpm（Corepack。Node 26 は Corepack を同梱しない）
- Windows では **WSL2（Ubuntu）または Git Bash**。`crbn` と `setup.sh` は POSIX 専用で、素の PowerShell / cmd では動かない

Windows の詳細手順はリポジトリ直下の [`windows_setup.md`](../windows_setup.md) です。リポジトリは Linux 側ファイルシステム（例: `~/dev`）に置き、Cursor は Remote WSL で開く、という前提です。

## 初回起動

```bash
git clone https://github.com/crbnos/carbon.git
cd carbon
npm install --global corepack@0.36.0
corepack enable
pnpm install
cp .env.example .env
pnpm dev
```

`pnpm dev` は `packages/dev/bin/crbn up --no-portless` です。Docker で Postgres、PostgREST、認証、ストレージ、リアルタイム、Inngest、Redis、メールキャッチャを上げ、マイグレーションと型生成のあとアプリを起動します。

| 面 | URL |
| --- | --- |
| ERP | http://localhost:3000 |
| MES | http://localhost:3001 |
| API（Supabase 面） | http://localhost:54321 |

開発用ログインは `test@carbon.ms` です。マジックリンクは省略されます。

デモデータを入れる例:

```bash
pnpm db:seed:dev -- --email test@carbon.ms --dataset satellite
```

データセット名: `satellite`, `robotics`, `precision`, `motor`

メール、Google / Microsoft ログイン、Stripe、PostHog、AI はローカルでは任意です。設定は `.env` です。

## `crbn` と worktree

一度 `source ./setup.sh` すると `crbn` が PATH に載ります。worktree ごとにスタックを分け、portless 利用時は `erp.<branch>.dev` のような HTTPS URL になります。

```bash
crbn checkout -b feat/my-thing
crbn up
crbn checkout 760
crbn status
crbn down
crbn reset
```

デフォルトは共有 Docker（`crbn-shared`）で、worktree ごとにデータベース `wt_<slug>` を持ちます。完全分離は `crbn up --isolated` です。

## よく使うコマンド

パッケージマネージャは **pnpm のみ** です。`npm` は使いません（Corepack 導入時を除く）。

```bash
pnpm exec turbo run typecheck --filter=<pkg>
pnpm run lint
pnpm run format
pnpm run test
pnpm run build
pnpm db:migrate:new <name>
pnpm db:migrate
pnpm run generate:types
pnpm run generate:mcp
pnpm db:check:datasets
pnpm db:check:backups
```

リポジトリ全体の typecheck はメモリを使い切るので、`--filter` で絞ります。ERP の typecheck と `generate:mcp` は重いので、メインの作業だけが実行し、`packages/dev/bin/heavy-lock` が worktree 横断で直列化します。

スキーマを変えたら、typecheck の前に `pnpm run generate:types` します。生成型は手で直しません。

## 変更時の約束（要約）

- 既存コンポーネントを先に探す（`packages/react/src/`、`apps/erp/app/components/`）
- 新しいレコード種別は、最も近い兄弟のルートと UI をファイル単位で真似る
- ループ内クエリ（N+1）をしない
- 認証、RBAC、マルチテナント、本番重要テーブルのスキーマは、変える前に確認する
- 資格情報をコミットしない
- 動作確認の前に「完了」と言わない

詳細は [`AGENTS.md`](../AGENTS.md) と `.claude/rules/` です。

## フォークで本家を追う

この作業コピーでは次のリモートが設定されています。

| リモート | URL |
| --- | --- |
| `origin` | フォーク（例: `https://github.com/macole/carbon.git`） |
| `upstream` | 本家 `https://github.com/crbnos/carbon.git` |

本家の最新を取る例:

```bash
git fetch upstream
git merge upstream/main
```

## 次に読む

- テストとデプロイ: [10-testing-and-deploy.md](./10-testing-and-deploy.md)
