# Carbon の計画・原価・品質

調査日: 2026-12-26

## スケジューリング

有限能力。前向きだけ。今より後、かつ前工程の完了後の最早に置く。納期から後ろ向きに錨を下ろさない。

出典: `docs/content/docs/reference/scheduling.mdx`、`packages/planning/docs/scheduling-data-structures.md`

能力を決めるもの:

1. 作業センター。同時に1操作。稼働時間、シフト、保全停止、休日。
2. 能力が要る工程では、資格のある人。マンニングボードの配置が先。いなければ floater。

複数の作業センターが同じ工程をできるとき、最も早く終わる方を選ぶ。開始済み操作は機械に残る。

期限種別（ASAP、Hard Deadline、Soft Deadline、No Deadline）は、配置の順位に使う。配置そのものは止めない。

操作には二つの日付がある。

- 予測開始・予測完了: エンジンの前向き配置。毎回計算し直す。
- 必要完了日（need-by）: ジョブ納期から逆算した目標。配置は縛らない。

プランナーが触る画面:

- Priorities: 納期、作業センター、dispatch priority
- Forecast: 予約のガントと、遅れの理由
- Resource Planning: 人とステーション
- Outbound: 出荷予定

MES の Schedule は読むだけ。

「次の仕事を取れ」設定がオンなら、作業者は Next up 以外を開始できない。  
テスト: `refuses an operation that is not its work center's next job, naming the next one`

テスト例:

- `a location's schedule run` starts machine-only work that comes up after closing when the machine opens
- `persistLocationWrites` writes the jobs' plan and replaces their reservations

## MRP

MRP は提案する。既定では自動発注しない。Order / Make は人が押す。

需要: 受注残、ジョブ材料、予測、プロジェクト。  
供給: 手持、未完了ジョブ、未入荷発注。

Make to Order の受注行は、ジョブを起こして供給する。材料の不足は MRP が見る。

出典: `docs/content/docs/reference/planning.mdx`、`packages/planning/docs/mrp-system.md`、`docs/content/guides/plan.mdx`

個別受注の機械工場では、完成品の見込み生産より、材料（棒材）の購買提案の方が物語に使いやすい。

## 原価

WIP はテーブルではない。総勘定元帳の WIP 勘定に、ジョブ ID で付いた残高。

WIP に入るもの:

- 材料の出庫とバックフラッシュ
- 生産イベント（Setup / Labor / Machine）を作業センター料率で計上
- 外注の入荷（`job_wip_balance`）

完成: 累積 WIP を完成品へ。標準原価との完成差異は出さない。  
出荷: 在庫層から COGS。  
クローズ: 残 WIP を Production Variance へ。

テスト: `close-job writes a Provisional variance before the cutover and a Posted one after it`

出典: `docs/content/guides/job-costing.mdx`、`docs/content/guides/job-finish-close.mdx`

小説での使い方: 機械の稼働率を上げても、WIP と遅れが残る場面。作業センター料率は見えるが、TOC のスループット会計そのものではない。

## 品質

- 検査計画: `inspectionDocument`
- 検査ロットの発生源: Receipt / Job Operation / Manual
- Job Operation ロット: ERP は判定を記録する。完成・スクラップ・リワークは MES が決める。
- Issue（画面名）: テーブルは `nonConformance`
- 入荷検査: 判定まで保留棚に置く

スクラップは目標数量を満たさない。追跡品は代替シリアルを起こし、工程を再開する。  
出典: `docs/content/docs/reference/scrap.mdx`、`apps/erp/app/modules/quality/AGENTS.md`

機械工場では、CMM と初品が制約候補になる。Carbon は検査操作とロットでそれを記録できる。待ち行列を「制約バッファー」としては扱わない。

## 人と設備

- Location、Work center、Process、Ability、Shift
- Process に Requires Ability を付けると、資格のない人は警告または拒否
- 保全ディスパッチが作業センターをオフラインにできる

出典: `apps/erp/app/modules/resources/AGENTS.md`、`docs/content/docs/reference/work-centers.mdx`
