# 08. プラットフォーム内部

業務モジュールの下にある、DB、認証、API、ジョブ、リアルタイムの説明です。

## データベース

パッケージ: `@carbon/database`（`packages/database/`）

| 項目 | 内容 |
| --- | --- |
| マイグレーション | `packages/database/supabase/migrations/`。作成時点で 1,684 個の `.sql` |
| 新規作成 | `pnpm db:migrate:new <name>` |
| 適用 | `pnpm db:migrate`（実体は `crbn migrate`） |
| 型生成 | `pnpm run generate:types`。出力は `packages/database/src/types.ts` など |
| サーバー SQL | Kysely。プールは `getProcessPool`、取引は `withTransaction` |
| PostgREST 風 API | `database(client)` |

### マルチテナント

業務テーブルの約束事（`.claude/rules/conventions-database.md`）:

- 主キーは `PRIMARY KEY ("id", "companyId")`
- `"companyId"` は `company` への外部キー
- `id` の既定値は Postgres 関数 `id()`。接頭辞付きなら `id('plo')` のようにする
- 監査列: `createdBy`, `createdAt`, `updatedBy`, `updatedAt`

例外として、`scriptRun` は `companyId` を持たず、ユーザー設定系の一部テーブルは単一キーです。詳細は `packages/database/AGENTS.md` です。

アプリの Kysely 書き込みで `companyId` を外すことは禁止です。

### RLS と権限ページ

ポリシーはマイグレーションに直書きせず、`packages/database/src/authz/manifest.ts` が正本です。`pnpm db:migrate` が同期します。

権限の単位は **Page** です。レジストリは `packages/database/src/access/pages/` にモジュールごとのファイルがあります。ゲートの例: `Permissions.Inventory.Receipts.Edit`。

TypeScript の `levelOf` と SQL の `util.access_level` は同じ規則の双子です。片方だけ変えるとずれます。

状態の遷移可否は `packages/database/src/lifecycle/<table>.ts` にあります。

## 認証と認可

パッケージ: `@carbon/auth`

- すべての loader / action の入口は `authorize(request, gate?)`
- 会社内ロール: `employee` / `customer` / `supplier`
- **Member**: 従業員、または権限を持つ API キー
- **Portal account**: 顧客または仕入先。通常のアプリルートは 403。自分自身の操作だけ `allowPortalAccounts`
- クレームは Redis にキャッシュする。権限マイグレーション後はフラッシュが必要
- API キーは `Authorization: Bearer crbn_…` または `carbon-key`

### MES コンソール PIN

共有端末では 4 桁 PIN でオペレーターを切り替える。PIN 済みオペレーターの権限でゲートを通し、`userId` はオペレーター、端末セッション自体は従業員のままです。誰も PIN していない端末は、`allowUnpinnedConsole` が無いルートで 403 になり、MES が PIN パッドを出します。

実装: `packages/auth/src/services/console-pin.server.ts`、案内: `packages/auth/docs/console-terminal.md`

## HTTP API と MCP

同じ業務操作が、画面、REST、MCP から呼ばれます。

| 入口 | 場所 |
| --- | --- |
| 操作定義 | 各モジュールの `{module}.server.ts`（`defineServiceFn`） |
| 集約 | `apps/erp/app/modules/router.server.ts` |
| REST v1 | `POST /api/v1/{module}/{operation}` → `apps/erp/app/routes/api+/v1+/$.ts` |
| OpenAPI | `/api/v1/openapi.json` |
| MCP | `apps/erp/app/routes/api+/mcp+/_index.ts`。実装の本体は `@carbon/ee/mcp` |
| マニフェスト生成 | `pnpm run generate:mcp` |

API キーは Settings → API Keys で作ります。Cloud では Business 以上、セルフホストで API / MCP を使うには商用ライセンスが必要、と README にあります。

操作がサービス層に無いテーブル参照は Data API（PostgREST）です。こちらも権限の範囲だけが見えます。

## バックグラウンドジョブ

パッケージ: `@carbon/jobs`。実行基盤は Inngest です。

- アプリからの起動: `trigger()` / `batchTrigger()`（`@carbon/lib` または `@carbon/jobs`）
- ERP が `apps/erp/app/routes/api+/inngest.ts` で関数を提供する
- MES 側に Inngest ルートは見当たらない
- 関数の種類: 通知、イベント（Webhook / Workflow / Sync / Search / Audit / Embedding / Issue sync など）、cron、連携、長時間タスク

ジョブは ERP モジュールを直接 import せず、`@carbon/api` の posting 登録を通じて業務処理を呼びます。

## クライアントキャッシュとリアルタイム

パッケージ: `@carbon/query`

- `cachedClientLoader` が会社・パス・検索条件で loader 結果をキャッシュする
- リアルタイムは `postgres_changes` ではなく **broadcast**
- 対象テーブルはイベント添付で決まり、`REALTIME_TABLES` になる
- ライブ一覧は IndexedDB と変更ログのカーソルを使う

## ファイル、印刷、i18n

- アップロードと MIME: `@carbon/files`
- PDF / メール / ラベル: `@carbon/documents`
- プリンタ: `@carbon/printing`
- 翻訳: `@carbon/locale`。対応言語に日本語（`ja`）がある。カタログは `packages/locale/locales/ja/erp.po` と `mes.po`

日付の扱いは JavaScript の `Date` ではなく `@internationalized/date` と `@carbon/utils` の日付関数です。会社や拠点の「今日」はタイムゾーン付きで、SQL の `CURRENT_DATE`（UTC）とは別です。

## 次に読む

- 開発手順: [09-development.md](./09-development.md)
