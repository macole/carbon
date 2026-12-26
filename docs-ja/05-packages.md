# 05. 共有パッケージ

`packages/` には 31 ディレクトリがあります。各パッケージの詳細は、そのディレクトリの `AGENTS.md` が入口です。

## データと認証

| パッケージ | 役割 |
| --- | --- |
| `@carbon/database` | スキーマ、マイグレーション、生成型、Postgres / Kysely / PostgREST クライアント、権限マニフェスト |
| `@carbon/auth` | セッション、ルートゲート、API キー、MFA / パスキー、Supabase クライアント、セキュリティミドルウェア |
| `@carbon/api` | `defineServiceFn`、posting、権限、操作マニフェストの型 |
| `@carbon/env` | 環境変数の検証。秘密はサーバー側に留める |

## UI とフォーム

| パッケージ | 役割 |
| --- | --- |
| `@carbon/react` | 共有 UI（Radix、React Aria、Tailwind） |
| `@carbon/form` | `ValidatedForm` とフィールド。zod + FormData |
| `@carbon/query` | TanStack Query の loader キャッシュ、無効化、リアルタイム、ライブ一覧 |
| `@carbon/account` | ERP / MES / Starter 共通のアカウント設定モーダル |
| `@carbon/tiptap` | リッチテキスト |
| `@carbon/viewer` | 3D モデルと組立アニメーション |
| `@carbon/locale` | Lingui ランタイムと `.po` カタログ |

## 業務エンジンと文書

| パッケージ | 役割 |
| --- | --- |
| `@carbon/planning` | MRP とスケジューリング |
| `@carbon/documents` | PDF、メール、ZPL ラベル、QR / バーコード、文書テンプレート |
| `@carbon/printing` | プリンタ振り分け、印刷キュー、ProxyBox |
| `@carbon/files` | ストレージキー、MIME、CSV、画像、CAD |
| `@carbon/notifications` | 通知イベントの分類（I/O なし） |
| `@carbon/workflows-core` | ワークフロー・トリガーの契約（zod）。コミュニティ側ライセンス |
| `@carbon/onboarding` | Implementation Hub。公式 docs では意図的に扱わない |

## 実行基盤

| パッケージ | 役割 |
| --- | --- |
| `@carbon/jobs` | Inngest 関数。イベント、連携、通知、ワークフロー、cron |
| `@carbon/lib` | Inngest クライアント、メール / Slack、現場ヘルパー |
| `@carbon/kv` | Redis、レート制限、ロックアウト |
| `@carbon/logger` | LogTape と OpenTelemetry |
| `@carbon/serve` | セルフホスト用 Fastify + React Router |
| `@carbon/errors` | `ServiceError` と拒否理由 |
| `@carbon/utils` | 日付、精度、BOM、整形などの純粋関数 |
| `@carbon/stripe` | Carbon Cloud の課金と、請求向け Stripe Connect |

## 商用

| パッケージ | 役割 |
| --- | --- |
| `@carbon/ee` | エンタープライズ機能と連携。商用ライセンス |

`packages/ee/src/` の主な領域:

- 会計連携: `xero`, `quickbooks`, `sage`, `rillet`, `accounting`
- 課題連携: `jira`, `linear`, `issue-sync`
- CAD / 現場: `onshape`, `paperless-parts`, `oee`, `sense`, `mount`, `radan`
- 支出: `ramp`, `spend`
- 認証: `sso`
- 自動化: `workflows`, `integrations`, `mcp`, `zapier`
- プロジェクト / 契約: `project-control`, `project-revenue`, `contract-financing`, `indirect-rates`, `pegging`
- その他: `approvals`, `audit`, `rules`, `slack`, `gmail`, `google-calendar`, `email`, `stripe-connect`

連携レジストリで `active: false` のものは、公式 docs と同様に「出荷済み」としては扱いません。

## 開発と品質

| パッケージ | 役割 |
| --- | --- |
| `@carbon/dev` | `crbn` CLI。worktree、Docker、マイグレーション、portless |
| `@carbon/harness` | エージェントのビルドループ |
| `@carbon/config` | Vitest / TypeScript / Tailwind の共有設定 |
| `@carbon/testing` | E2E ヘルパー、テスト ID、CI 分割 |

`packages/` の外:

| 名前 | 場所 | 役割 |
| --- | --- | --- |
| `@carbon/checks` | `ci/checks/` | 適合チェック、ライセンスヘッダ、ベースライン |
| `@carbon/content` | `docs/content/` | 公式 MDX、用語集、エージェント向けコーパス |

## 依存の向き

大まかには次の向きです。

```
apps  →  packages（auth, api, react, form, query, …）
packages/utils  →  packages/database
packages/database  ↛  packages/utils
packages/database  ↛  apps
```

生成された DB 型（`packages/database/src/types.ts` など）は手編集しません。マイグレーションのあとに `pnpm run generate:types` します。

## 次に読む

- モジュール: [06-erp-modules.md](./06-erp-modules.md)
- プラットフォーム: [08-platform.md](./08-platform.md)
