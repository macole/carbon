# 12. 用語集

コードと公式 docs でよく出る語です。画面上の日本語は `packages/locale/locales/ja/` のカタログが正です。

| 用語 | 意味 |
| --- | --- |
| Company | テナント。ほぼすべての業務行が `companyId` を持つ |
| Item | 品目。部品、材料、工具、消耗品、サービス |
| Make method | 品目の作り方。BOM（材料）と BOP（工程）。版がある |
| BOM | 部品表 |
| BOP / Routing | 工程順 |
| Revision | 品目の改訂 |
| Change notice | 設計変更の通知。テーブル名は `changeOrder*` 系 |
| Job | 製造の作業指示。Work order と同義で使われる |
| Job operation | ジョブ上の一工程 |
| Work center | 機械や作業場所。スケジュールと MES の単位 |
| MES | 現場実行アプリ |
| Traveler | 現場が追う作業票。スキャン対象 |
| MRP | 資材所要量計画 |
| Planned order | MRP が出す計画上の供給。確定すると実行レコードへ |
| Receipt | 入荷 |
| Shipment | 出荷 |
| Picking list | ピッキング指示 |
| Tracked entity | ロットまたはシリアルの追跡単位 |
| Traceability | ロット / シリアルの系図 |
| Issue / NCR | 品質イシュー。不適合 |
| Inspection lot | 検査の実行単位 |
| Disposition | 不適合の処置 |
| CAPA | 是正・予防処置 |
| Quote | 見積 |
| Sales order | 受注 |
| Purchase order | 発注 |
| RMA | 顧客返品 |
| Invoice | 請求。売上と仕入がある |
| Settlement | 請求と支払の消込 |
| Journal | 仕訳 |
| Cutover | 会計を使い始める切替。開始残高を入れる |
| WIP | 仕掛品。製造イベントに応じて元帳へ載る原価 |
| Posting | 業務イベントを在庫や会計へ載せる処理 |
| RLS | 行レベルセキュリティ |
| Page permission | 権限の単位。モジュール内の画面 / 資源 |
| Portal account | 顧客または仕入先のログイン |
| Console PIN | MES 共有端末でオペレーターを切り替える PIN |
| Service function | `defineServiceFn` で定義した操作。API / MCP と共有 |
| Posting seam | ジョブが ERP 業務処理を呼ぶ境界 |
| Inngest | バックグラウンドジョブ基盤 |
| crbn | ローカル開発 CLI |
| Worktree | ブランチごとの作業コピー。スタックを分けられる |
| EE | Enterprise。`packages/ee` と `.ee.` ファイル |
| MCP | AI エージェント向けのツールプロトコル |
| Assembler | STEP 変換と動作計画の Rust サービス |
| Custom fields | レコードに足す JSON 拡張項目 |
| Sequence | 見積番号などの採番規則 |

公式の用語ポップオーバーは `docs/content/src/glossary/` です。翻訳用の承認語は `packages/locale/locales/glossary.json` です。

## 次に読む

- ソースの入口: [13-source-map.md](./13-source-map.md)
