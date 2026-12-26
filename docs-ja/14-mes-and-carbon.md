# 14. 通常の MES と Carbon の違い

この文書は、Carbon を初めて読む人向けです。一般的な MES の役割と、このリポジトリの実装を並べます。画面の操作手順は公式 Guides を見てください。

根拠: [`README.md`](../README.md)、[`apps/mes/app/services/erp.ts`](../apps/mes/app/services/erp.ts)、[`packages/api/src/postings.ts`](../packages/api/src/postings.ts)、[`apps/mes/app/components/JobOperation/AGENTS.md`](../apps/mes/app/components/JobOperation/AGENTS.md)

## 通常の MES が担うこと

MES（Manufacturing Execution System）は、工場の床で「いま何を、どの機械で、誰がやっているか」を記録する層です。よくある構成では、上位の ERP や計画システムから作業指示を受け取り、現場端末で開始、完了、材料、品質を集め、結果を上位へ返します。

そのため、単独の MES は次を自分では持ちません。

- 見積、受注、購買、請求
- 品目マスタと BOM の版管理の正本
- 総勘定元帳
- 会社全体の需要計画

現場の実行記録と、事務所の計画・会計が別システムだと、ジョブ、在庫、原価の数字がずれます。つなぎはバッチや個別連携になります。

## Carbon が違う点

Carbon は MES 単体ではありません。README は、ERP、MRP、MES、QMS を一つのシステムにまとめ、計画、現場実行、品質、実際の原価を一つの仕組みで扱う、と書いています。

事務所は ERP（`apps/erp`）、現場は MES（`apps/mes`）です。どちらも同じ Postgres を見ます。MES は在庫、原価、仕訳を自分のサービスで組み立てず、ERP の内部 posting へ送ります。入口は `apps/mes/app/services/erp.ts` の `erpPosting` です。送り先は `ERP_URL` の ERP で、契約は `packages/api/src/postings.ts` の `MES_POSTINGS` です。

```mermaid
flowchart LR
  Plan[ERP でジョブを Ready にする] --> Floor[MES で開始と完了]
  Floor --> Post[ERP の posting]
  Post --> Stock[在庫と原価]
  Post --> GL[仕訳]
```

## 役割の分け方

| 層 | Carbon での場所 | すること |
| --- | --- | --- |
| 計画 | `@carbon/planning`。ERP または Inngest の中で動く | MRP、有限能力スケジュール、納期の見込み |
| 事務所 | `apps/erp` | 見積、受注、購買、品目、ジョブのリリース、品質の処置、会計 |
| 現場 | `apps/mes` | キュー、タイマー、スキャン、完了数量、検査の入力、保全 |
| 共有ルール | `packages/lib/src/production/` | タイマー開始と終了、開始ゲート、作業単位の解決 |
| 記録の正本 | Postgres | ジョブ、在庫、品質、仕訳。会社は `companyId` で分かれる |

ジョブの状態は `packages/database/src/lifecycle/job.ts` にあります。事務所の画面では `Ready` を Released と表示します。現場に出るのは `activeJobStatuses` の `Ready`、`In Progress`、`Paused` です（`packages/database/src/utils.ts`）。バッチに入った工程は、ジョブではなくバッチがリリース済みであることが条件です。バッチが `Planned` のままでは現場で動きません（`packages/lib/src/production/floor.ts`）。`Paused` のジョブでは、再開するまで時間を記録できません。外注工程（Outside Processing）は現場では実行しません。

リリースは ERP の `releaseJobs` だけが `Ready` にします。対象は `Draft` と `Planned` です。リリースのあと、そのロケーションのスケジュールが走ります。

## 現場で MES がすること

キューの並びは `apps/mes/app/utils/queues.ts` です。オペレーション、担当、進行中、最近、ジョブ、保全、ピッキング、サービス、検査、ラインフィード、材料要求があります。

主な操作は次のとおりです。

- タイマーの開始と終了。開始の前に、一時停止、能力、保全、工程順、次ジョブ、機械の使用中を見る（`apps/mes/app/utils/startGates.ts`）
- 完了数量、スクラップ、手直し、消費の取消
- トラベラーのスキャン。ラベルの QR は `/x/traveler/<id>` を指す
- ピッキングと、ステーションへのラインフィード
- 検査ロットの測定と判定、品質イシュー
- 保全のディスパッチ、サービスジョブ、タイムシート
- 作業センターの壁面表示（`display+`）

タイマーを終えると、MES は `post-production-event` を ERP に送ります。ERP の `postProductionEvent` が、その時間の労務、機械、間接費を WIP に載せます。完了のとき、バックフラッシュの出庫は Complete のゲートを通ったあと、システムとして posting します。それ以外の書き込みは、操作した人として posting します。根拠は JobOperation の AGENTS.md です。

工程検査のロットでは、ERP は判定を記録します。部品を完了、スクラップ、手直しのどれにするかは MES が決めます（`apps/erp/app/modules/quality/AGENTS.md`）。

## コンソールと PIN

共有タブレットでは、端末のログインと、作業する人を分けます。端末アカウントのまま、PIN で入ったオペレーターの権限で操作します。端末自身のアカウントは時間を記録しません。実装は `apps/mes/app/services/console-pin.server.ts` と `console-mode.server.ts` です。

API キーでは MES を使えません（`apps/mes/app/middleware/user.ts`）。

## 通常の MES と比べたときの特徴

| 観点 | よくある MES | Carbon |
| --- | --- | --- |
| 製品の範囲 | 現場実行に特化する | ERP、MRP、MES、QMS が同じデータモデル |
| データの正本 | MES 用の DB を持ち、ERP と同期する | 一つの Postgres。MES と ERP が同じ行を見る |
| 完了の結果 | 上位システムへ実績を送る | 完了と同時に ERP posting が在庫、原価、仕訳を書く |
| 計画 | 上位の計画結果を受け取る | 計画は `@carbon/planning`。MES は実行する |
| 品質 | 検査端末、または別の QMS | 工程検査では ERP が判定を記録し、部品の扱い（完了、スクラップ、手直し）は MES が決める |
| 端末 | 個人ログイン、または共有端末 | コンソールモードと PIN。操作者は PIN で入った人 |
| 事務所との境界 | 連携インターフェース | MES に見積、購買、会計の画面はない。必要な画面は ERP へリンクする |

## Carbon の MES がしないこと

- 見積、受注、発注、請求、仕訳の入力画面は ERP にある
- オンボーディングのウィザードは MES にない。会社が無いときは ERP へ送る（`apps/mes/app/routes/_public+/setup-required.tsx`）
- バッチの詳細やジョブトラベラーの PDF など、事務所向けの画面は ERP の URL を指す（`apps/mes/app/utils/path.ts`）

## 次に読む

- アプリの一覧: [04-apps.md](./04-apps.md)
- 製造ジョブの流れ: [07-domain-flows.md](./07-domain-flows.md)
- 認証とコンソール: [08-platform.md](./08-platform.md)
- ソースの入口: [13-source-map.md](./13-source-map.md)
