# 02. アーキテクチャ

ERP と MES は React Router のアプリで、**一つの Postgres** の上に載っています。権限（RLS）、計算済み合計、変更イベントはデータベース側にあり、バックグラウンド処理は Inngest が ERP にコールバックして実行します。

根拠: [`README.md`](../README.md) の Architecture、[`AGENTS.md`](../AGENTS.md)

## 全体像

```mermaid
flowchart TB
  subgraph users [利用者]
    Office[事務所スタッフ]
    Floor[現場オペレーター]
    Portal[顧客 / 仕入先]
    Code[自社コード / AI]
  end

  subgraph apps [アプリ]
    ERP[ERP React Router]
    MES[MES React Router]
    API[HTTP API / MCP]
  end

  DB[(Postgres + RLS)]
  Jobs[Inngest ジョブ]
  Redis[(Redis)]

  Office --> ERP
  Floor --> MES
  Portal --> ERP
  Code --> API
  ERP --> DB
  MES --> ERP
  API --> DB
  DB --> Jobs
  ERP --> Redis
  Jobs --> ERP
```

MES は業務ルールを直接 DB に書くのではなく、ERP の posting 経由で書き込みます。実装は `apps/mes/app/services/erp.ts` です。

## リクエストの流れ（ERP）

1. ブラウザまたは API クライアントがルートに到達する。ルートは `apps/erp/app/routes/` のフラットファイルで、`remix-flat-routes` が組み立てる。
2. loader / action が `authorize(request, gate)` を呼ぶ。実装は `@carbon/auth`（`packages/auth/src/services/auth.server.ts`）。
3. 画面の書き込みは `@carbon/form` とモジュールの `{module}.models.ts` で検証し、`{module}.service.ts` の building block を呼ぶ。
4. API / MCP 向けの操作は `{module}.server.ts` の `defineServiceFn`。全モジュールは `apps/erp/app/modules/router.server.ts` に集約される。
5. 永続化は Postgres。テナント分離は RLS と `companyId`。
6. 保存後の副作用（メール、Webhook、会計同期、ワークフロー、監査ログなど）はイベント経由で Inngest が処理する。

HTTP API は `POST /api/v1/{module}/{operation}` です。ローカルでは ERP が `http://localhost:3000`、Supabase 系 API 面が `http://localhost:54321` です。

## データの置き場所

| 層 | 役割 |
| --- | --- |
| Postgres | 正本。会社スコープ、RLS、トリガー、合計、イベント |
| PostgREST | 許可されたテーブル / ビューへの Data API |
| Kysely | サーバー側の型付き SQL。トランザクションはここ |
| Redis | クレームキャッシュ、レート制限、印刷キューなど |
| オブジェクトストレージ | 文書、画像、CAD |

Supabase クライアントの連続書き込みはトランザクションになりません。複数書き込みは Kysely トランザクション（`ctx.transaction`）か、PostgREST からも呼ぶ必要がある場合は RPC を使います。

## アプリとパッケージの分担

- **アプリ** (`apps/`): 画面、ルート、モジュール配線
- **パッケージ** (`packages/`): 認証、DB、フォーム、UI、ジョブ、計画エンジンなど
- **Rust** (`apps/assembler` と `crates/`): STEP → GLB、衝突判定、動作計画。ERP / MES の起動には必須ではない

詳細は [04-apps.md](./04-apps.md) と [05-packages.md](./05-packages.md) です。

## 技術スタック

| 層 | 技術 |
| --- | --- |
| アプリ | React Router 7（Remix ではない）+ Vite + TypeScript |
| UI | Tailwind 4、Radix、React Aria、TanStack Table / Query |
| フォーム | Zod + `@carbon/form` |
| DB | Postgres、PostgREST、Kysely。ローカルは Supabase 互換スタック |
| API | oRPC + OpenAPI、MCP |
| AI | AI SDK（Anthropic / OpenAI） |
| ジョブ | Inngest（ERP の `api+/inngest` で提供） |
| キャッシュ | Redis |
| 3D / CAD | three.js / react-three-fiber、Rust + OpenCASCADE + FCL |
| 文書 | React PDF、React Email、TipTap |
| i18n | Lingui。日本語カタログあり |
| ツール | pnpm、Turborepo、oxlint、oxfmt、Vitest |
| 公式 docs | Next.js + Fumadocs |
| ホスティング | AWS + SST、または Docker によるセルフホスト |

バージョンの正本は `package.json`、`pnpm-workspace.yaml`、`.nvmrc` です。作成時点の Node は 26.14.0 です。

## 次に読む

- ディレクトリ: [03-repository.md](./03-repository.md)
- プラットフォーム内部: [08-platform.md](./08-platform.md)
