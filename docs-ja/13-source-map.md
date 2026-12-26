# 13. ソースの入口

「どこを開けばよいか」の早見表です。

## 全体

| 知りたいこと | 開くファイル |
| --- | --- |
| 製品の説明 | `README.md` |
| 開発規約の全体 | `AGENTS.md` |
| 横断ルール | `.claude/rules/` |
| 公式の操作説明 | `docs/content/guides/` |
| 公式の項目定義 | `docs/content/docs/reference/` |

## アプリ

| 知りたいこと | 開くファイル |
| --- | --- |
| ERP のルート組み立て | `apps/erp/app/routes.ts` |
| ERP の操作一覧 | `apps/erp/app/modules/router.server.ts` |
| ERP の業務モジュール | `apps/erp/app/modules/<module>/` |
| MES の現場サービス | `apps/mes/app/services/` |
| MES のジョブ操作画面 | `apps/mes/app/components/JobOperation/` |
| MES から ERP への書き込み | `apps/mes/app/services/erp.ts` |
| 通常の MES との違い | `docs-ja/14-mes-and-carbon.md` |
| Assembler | `apps/assembler/AGENTS.md` |

## データ

| 知りたいこと | 開くファイル |
| --- | --- |
| DB パッケージ案内 | `packages/database/AGENTS.md` |
| 最新スキーマ | `packages/database/supabase/migrations/` の新しいファイル |
| 生成型 | `packages/database/src/types.ts`（手編集しない） |
| RLS マニフェスト | `packages/database/src/authz/manifest.ts` |
| 権限ページ | `packages/database/src/access/` |
| 状態機械 | `packages/database/src/lifecycle/` |
| イベント添付 | `packages/database/src/event-system/attachments.ts` |
| テーブル規約 | `.claude/rules/conventions-database.md` |
| アクセスパターン | `.claude/rules/database-patterns.md` |

## 認証・API・ジョブ

| 知りたいこと | 開くファイル |
| --- | --- |
| `authorize` | `packages/auth/src/services/auth.server.ts` |
| 認証案内 | `packages/auth/AGENTS.md` |
| コンソール PIN | `packages/auth/docs/console-terminal.md` |
| サービス関数 | `packages/api/AGENTS.md` |
| REST v1 | `apps/erp/app/routes/api+/v1+/` |
| MCP | `apps/erp/app/routes/api+/mcp+/` |
| Inngest 提供 | `apps/erp/app/routes/api+/inngest.ts` |
| ジョブ一覧 | `packages/jobs/src/inngest/index.ts` |
| ジョブ案内 | `packages/jobs/AGENTS.md` |

## UI とクライアント

| 知りたいこと | 開くファイル |
| --- | --- |
| 共有 UI | `packages/react/src/` |
| フォーム | `packages/form/` と `.claude/rules/conventions-forms.md` |
| キャッシュとリアルタイム | `packages/query/AGENTS.md` |
| 日本語 UI 文言 | `packages/locale/locales/ja/` |

## 開発環境

| 知りたいこと | 開くファイル |
| --- | --- |
| `crbn` | `packages/dev/AGENTS.md` |
| 共有 Docker | `packages/dev/docker/` |
| Windows | `windows_setup.md` |
| 環境変数 | `.env.example` と `.claude/rules/environment-configuration.md` |
| E2E | `tests/e2e/README.md` |
| 適合チェック | `ci/checks/AGENTS.md` |

## モジュール案内がある場所

`apps/erp/app/modules/` で `AGENTS.md` があるもの:

`accounting`, `agent`, `inventory`, `invoicing`, `items`, `people`, `production`, `projects`, `purchasing`, `quality`, `resources`, `sales`, `service`, `settings`, `workflows`

`documents`, `shared`, `users` にはモジュール直下の `AGENTS.md` がありません。コードと、関係するパッケージ案内、公式 Reference を合わせて読みます。

## 読むときの注意

- 最初に見つかった古いマイグレーションではなく、そのテーブルを最後に触ったマイグレーションを見る
- ガイドとコードが違うときはコードを信じる
- 一般的な ERP の常識で WIP や支払の持ち方を推測しない。Carbon は固有の持ち方をする
- 無効な連携や未出荷の機能を、動いている機能として書かない
