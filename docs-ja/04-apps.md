# 04. アプリケーション

## ERP（`apps/erp`）

事務所向けの本体です。販売、購買、在庫、計画、品質、会計、設定を扱います。

| 項目 | 内容 |
| --- | --- |
| 開発 URL | http://localhost:3000（デフォルトスタック） |
| ルート | `apps/erp/app/routes/`。UI は多くが `x+`、API は `api+` |
| 業務ロジック | `apps/erp/app/modules/` |
| 画面部品 | `apps/erp/app/components/` |
| 本番起動 | `server/node.ts` が `@carbon/serve`（Fastify + React Router）を使う |

モジュール操作の一覧は `apps/erp/app/modules/router.server.ts` です。公開されている名前空間は次の 18 です。

`accounting`, `agent`, `documents`, `inventory`, `invoicing`, `items`, `people`, `production`, `projects`, `purchasing`, `quality`, `resources`, `sales`, `service`, `settings`, `shared`, `users`, `workflows`

ファイルシステム上には空の `account/` と `api/` もあります。アカウント設定は `packages/account`、HTTP / MCP 契約は `packages/api` と `routes/api+` です。

各モジュールの説明は [06-erp-modules.md](./06-erp-modules.md) です。

## MES（`apps/mes`）

機械の横のタブレット向けアプリです。計画担当が ERP でジョブをリリースし、オペレーターが MES で実行します。

| 項目 | 内容 |
| --- | --- |
| 開発 URL | http://localhost:3001 |
| インポート別名 | `#/*` |
| サービス | `apps/mes/app/services/` |
| 現場画面 | `apps/mes/app/routes/x+/` |

主な現場操作:

- オペレーション盤と詳細、タイマー開始 / 終了
- ピッキング、ラインフィード、材料要求
- トラベラーのスキャン
- スクラップ、手直し、消費取消
- 品質イシュー、サービスジョブ、タイムシート、保全
- コンソールモードと PIN

ジョブ操作画面の規約は `apps/mes/app/components/JobOperation/AGENTS.md` です。製造の共有ロジックは `packages/lib/src/production/` にあります。通常の MES との違いは [14-mes-and-carbon.md](./14-mes-and-carbon.md) です。

コンソールでは、端末アカウントは従業員のまま、PIN で入ったオペレーターの権限で操作します。詳細は [08-platform.md](./08-platform.md) です。

## Academy（`apps/academy`）

研修用アプリです。コース、レッスン、チャレンジのルートがあります。起動は `pnpm dev:academy` です。デフォルトの `pnpm dev` が Academy まで起動するかは、README の開発 URL 表には出ていません。

製品説明では ERP + MES が柱で、Academy は動画レッスンの置き場です。

## Starter（`apps/starter`）

Carbon API の上に自社アプリを載せる例です。認証ルートと、ERP へのプロキシ（`routes/x+/proxy.$.tsx`）があります。起動は `pnpm dev:starter` です。

Carbon を中心に、独自の販売画面や現場画面を足すための出発点です。

## Assembler（`apps/assembler`）

Rust の HTTP サービスです。STEP を GLB に変換し、組立グラフ、動作計画、最適化、サムネイル、PMI を扱います。

- バイナリ入口: `apps/assembler/src/main.rs`
- `apps/assembler/package.json` の npm パッケージは SST デプロイ用で、Rust 本体ではありません
- `crbn up` はビルド済みバイナリがあるときだけ起動します
- 無くても ERP / MES は動きます。使えないのは `/convert` と `/plan` です

ビルド手順は英語 README の “Optional: the assembler geometry service” を見てください。成果物の表示は `@carbon/viewer` です。

## 公式ドキュメントサイト（`docs/`）

Next.js + Fumadocs です。コンテンツは `docs/content/`（`@carbon/content`）にあります。

| 面 | 場所 | 役割 |
| --- | --- | --- |
| Guides | `docs/content/guides/` | 業務の流れを追う物語 |
| Reference | `docs/content/docs/reference/` など | エンティティ、項目、状態 |
| Building | `docs/content/docs/building/` | 開発者向け |
| Integrations | `docs/content/docs/integrations/` | 連携 |
| Platform | `docs/content/docs/platform/` | セルフホスト、ライセンスなど |
| API | ビルド時生成 | 手編集しない |

この `docs-ja/` は公式サイトの翻訳ではありません。

## 次に読む

- パッケージ: [05-packages.md](./05-packages.md)
- 業務モジュール: [06-erp-modules.md](./06-erp-modules.md)
