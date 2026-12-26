# Carbon の個別受注（Make to Order）経路

調査日: 2026-12-26  
根拠: 製品ガイド、参照ページ、モジュール `AGENTS.md`、統合テスト名。

## 一本の流れ

個別受注の機械部品は、次の順で Carbon を通る。

1. 顧客 RFQ（任意）
2. 見積（任意）
3. 受注
4. ジョブ
5. リリースとスケジュール
6. MES での実行
7. ジョブ完成（在庫へ入庫）
8. 出荷
9. 請求と入金

見積からジョブは作れない。順序は見積 → 受注 → ジョブ。  
出典: `docs/content/docs/reference/quotes.mdx`、`docs/content/guides/quote-to-cash.mdx`

Make to Order のジョブも、完成品は一度在庫へ入る。ジョブから顧客へ直送しない。  
出典: `docs/content/guides/job-finish-close.mdx`、`docs/content/docs/reference/jobs.mdx`

## 販売

### RFQ

状態: `Draft` → `Ready for Quote` → `Quoted` / `Closed`。  
出典: `packages/database/src/lifecycle/salesRfq.ts`

テスト例:

- `setting an RFQ Ready for Quote` tells the company's RFQ group
- `converting an RFQ a sales rule fires on` is refused for an error even when acknowledged
- `converting an RFQ with a line no item matches` converts, making the part, with Create on Parts

### 見積

状態: `Draft` → `Sent` → `Ordered` / `Partial` / `Lost` / `Cancelled` / `Expired`。  
行には数量ブレークがある。デジタル見積では、顧客がリンクから受諾できる。

テスト例:

- `finalizing a quote` is refused when its PDF cannot be made, and stays a Draft
- `accepting a digital quote` makes one order, however often the link is used
- `a quote with no location converts to an order at the first location`

見積の納期確認: 変換前に、数量ごとのリードタイムで On time / Earliest を出す。確認は警告だけ。能力も在庫も予約しない。

### 受注

状態: `Draft` → `Needs Approval` → `To Ship and Invoice` → `To Ship` / `To Invoice` → `Completed`。  
Make to Order 行のジョブが終わっていない間、一覧の表示は `In Progress` になる。保存状態は変わらない。

行の Method: Make to Order / Pull from Inventory / Purchase to Order。

納期チェックのレベル: None / Lead Time / Stock / Capacity。  
Capacity では、既存キューの後ろに仮想ジョブを置く。合格しても予約はしない。  
出典: `docs/content/docs/reference/sales-orders.mdx`

## ジョブ化

操作: `convertSalesOrderLinesToJobs`（`apps/erp/app/modules/production/production.service.ts`）。

対象:

- 行の `methodType` が Make to Order
- 品目がある
- その行にまだジョブがない

数量は `itemReplenishment.lotSize` で分割できる。納期は行の `promisedDate`。期限種別は Hard Deadline。

受注なしのジョブも作れる（`createJob`）。見積なしの受注も作れる。

テスト例:

- `a job takes the item's active method, and each made part's under it, sized for its quantity`
- `converts no sales order line whose item an unreleased change notice holds`
- `creates a job only as Draft or Planned`

## メソッド

Make method = BOM（`methodMaterial`）+ ルーティング（`methodOperation`）。  
ジョブは Get Method でマスタのコピーを持つ。進行中のジョブは、後のマスタ変更では動かない。

機械加工の典型:

| 現場 | Carbon |
| --- | --- |
| 完成部品 | Part、Method type = Make to Order |
| 棒材・板材 | Material。親へは Pull from Inventory が多い |
| 鋸、旋盤、フライス、バリ取り | Process 操作。作業センターは会社が定義する |
| 最終検査、初品 | Inspection 操作 |
| 熱処理、アルマイト、めっき | Outside Processing 操作 |

操作種別: Process / Assembly / Inspection / Outside Processing。  
出典: `docs/content/docs/reference/jobs.mdx`、`docs/content/docs/reference/methods.mdx`

Carbon に鋸・旋盤・フライスの固定列挙はない。プロセス名はマスタデータ。

## 計画とリリース

ジョブ状態: Draft → Planned → Ready（画面では Released）→ In Progress → Paused → Completed → Closed。ほかに Cancelled。

- Plan: 需要は見える。現場ボードには出ない。
- Release: Ready にし、スケジュールし、材料不足を扱う。

テスト例:

- `planDraftJob` recalculates the job, makes it Planned, then runs MRP
- `releaseCheckedJobs` recalculates and plans the job, then makes it Ready
- `releaseJobs` releases Draft and Planned jobs in job order, schedules each location once, and lists the rest
- `releaseJobs` puts its jobs' outside work on one purchase order, which a later call keeps or must choose

Planned のジョブは MRP の供給に数える。スケジューラが置くのは Ready / In Progress / Paused。  
出典: `apps/erp/app/modules/production/AGENTS.md`

## 購買（材料と外注）

材料: 購買 RFQ → 仕入先見積 → 発注 → 入荷。RFQ は任意。  
出典: `docs/content/guides/rfq-to-po.mdx`

外注: リリース時に `purchaseOrderFromJob`。MES では外注操作の Start は拒否される。  
テスト: `a Start on an Outside Processing operation is refused and writes no timer`

入荷は受注残と請求を別々に追う。  
出典: `docs/content/guides/receive-and-bill.mdx`

## 現場（MES）

リリース済み作業が、作業センター列の Schedule に出る。MES のボードは表示だけ。並べ替えは ERP。

操作: Start / Pause、Issue Material、Log Completed / Scrap / Rework、Finish。

ピッキングは倉庫からラインサイドへの移動。消費ではない。  
追跡品はスキャン出庫。非追跡品は完了時バックフラッシュ。

テスト例:

- `refuses an operation that is not its work center's next job, naming the next one`
- `Complete refuses a unit on hold for an open quality issue`
- `an accepted lot completes its held serial only after Quality releases it`

出典: `docs/content/guides/floor.mdx`、`docs/content/docs/reference/mes.mdx`、`docs/content/docs/reference/picking.mdx`

## 完成・出荷・請求

1. Complete Job: WIP を実原価で完成品在庫へ。
2. 出荷を Post: 在庫を減らし、COGS を書く。請求は自動では作らない。
3. 請求を Post し、入金を当てる。

出典: `docs/content/guides/job-finish-close.mdx`、`docs/content/guides/order-to-cash.mdx`

## 小説で使う一次ソース

- 流れ: `docs/content/guides/`
- 項目と状態: `docs/content/docs/reference/`
- 変換とリリース: `apps/erp/app/modules/sales/`、`apps/erp/app/modules/production/`
- 現場: `apps/mes/`、`packages/lib/src/production/`
