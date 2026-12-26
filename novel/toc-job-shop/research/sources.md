# 出典一覧

## Carbon（リポジトリ内）

- `docs/content/guides/quote-to-cash.mdx`
- `docs/content/guides/order.mdx`
- `docs/content/guides/order-to-cash.mdx`
- `docs/content/guides/build.mdx`
- `docs/content/guides/plan.mdx`
- `docs/content/guides/floor.mdx`
- `docs/content/guides/rfq-to-po.mdx`
- `docs/content/guides/receive-and-bill.mdx`
- `docs/content/guides/job-costing.mdx`
- `docs/content/guides/job-finish-close.mdx`
- `docs/content/guides/ship.mdx`
- `docs/content/docs/reference/quotes.mdx`
- `docs/content/docs/reference/sales-orders.mdx`
- `docs/content/docs/reference/jobs.mdx`
- `docs/content/docs/reference/methods.mdx`
- `docs/content/docs/reference/routings.mdx`
- `docs/content/docs/reference/scheduling.mdx`
- `docs/content/docs/reference/planning.mdx`
- `docs/content/docs/reference/mes.mdx`
- `docs/content/docs/reference/picking.mdx`
- `docs/content/docs/reference/scrap.mdx`
- `docs/content/docs/reference/work-centers.mdx`
- `apps/erp/app/modules/*/AGENTS.md`（sales, production, items, inventory, purchasing, quality, resources）
- `packages/planning/AGENTS.md`
- `packages/planning/docs/mrp-system.md`
- `packages/planning/docs/scheduling-data-structures.md`
- `apps/mes/app/components/JobOperation/AGENTS.md`
- `packages/database/src/lifecycle/salesRfq.ts`
- `packages/database/src/lifecycle/job.ts`
- `apps/erp/app/modules/production/production.service.ts`（`convertSalesOrderLinesToJobs`）
- 統合テスト: `cd tests && pnpm exec vitest list integration/sales integration/production integration/planning integration/mes`

## TOC と物語構成

- https://www.diamond.co.jp/book/9784478420409.html
- https://www.tocinstitute.org/the-goal-summary.html
- https://www.tocinstitute.org/five-focusing-steps.html
- https://fredlybrand.com/2021/03/23/goldratts-the-goal-just-the-plot-chapter-by-chapter-scene-by-scene/
- https://www.litcharts.com/lit/the-goal-a-process-of-ongoing-improvement/summary
- https://www.goldratt.co.jp/books
- http://www.j-toc.jp/library/books.html

## ジョブショップ TOC

- https://tocatlas.com/s-dbr
- https://tocatlas.com/buffer-management
- https://www.toc-goldratt.eu/en/product/from-dbr-to-simplified-dbr-for-make-to-order-chapter-9-of-the-theory-of-constraints-handbook
- https://www.scienceofbusiness.com/files/2006%20Using%20SDBR%20in%20Rapid%20Response%20Project2%20by%20Eli%20Schragenheim.pdf
- https://www.theleansuite.com/blogs/toc-job-shop-manufacturing-constraint-based-scheduling
- https://www.mmsonline.com/columns/revisit-the-goal
- https://www.velocityschedulingsystem.com/
- https://mfgresilience.com/throughput-accounting/

## Web 調査の詳細

- `research/08-web-survey.md` に、2026-12-26 の Web 調査の出典をまとめた。

## 機械加工の業務

- https://uptool.com/resources/typical-machine-shop-rfq-process
- https://uptool.com/resources/job-shop-manufacturing
- https://customiser.ai/blog/job-shop-quoting-process
- https://lumina-business-advisory.com/answers/how-to-quote-machine-shop-work
- https://www.goscpm.com/post/from-drawing-to-delivered-part-scpm-s-process
- https://www.newaymachining.com/blogs/from-cad-to-finished-part-the-complete-cnc-machining-order-workflow
- https://keshraghtech.com/operations-insights/identify-bottlenecks-in-manufacturing
- https://keshraghtech.com/operations-insights/every-job-is-urgent
- https://keshraghtech.com/operations-insights/what-breaks-production-flow-in-cnc-job-shops
- https://uptool.com/resources/what-is-machine-shop
- https://prolificcnc.com/quote-cnc-machining-jobs-accurately/
- https://machinescheduler.com/blog/028-quoting-job-shop-due-date-confidence
- https://tocatlas.com/buffer-management
- https://www.emerald.com/mbe/article/9/1/76/283281/The-Goal-A-Process-of-Ongoing-Improvement
