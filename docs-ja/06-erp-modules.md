# 06. ERP 業務モジュール

場所は `apps/erp/app/modules/` です。ルーターに載っている 18 名前空間を中心に説明します。状態の正確な文字列は、各モジュールの `AGENTS.md` とライフサイクル定義（`packages/database/src/lifecycle/`）が正本です。

## 販売から請求まで

### `sales`

顧客、商談、RFQ、見積、受注、RMA、販売ルール、ポータル、レンタル契約（貸手）、顧客契約。

- 見積はリビジョンを持つ
- 文書変換（見積 → 受注など）は `shared` の `convertDocument`
- RMA にはサービス / 保証のための返品種別がある
- 契約の請求基準は Schedule と Project

案内: `apps/erp/app/modules/sales/AGENTS.md`

### `invoicing`

売掛 / 買掛の補助元帳。売上請求、仕入請求、クレジット / デビットメモ、支払、カード利用、精算。

- Partial Paid や Overdue は保存値ではなく導出
- 支払依頼は Planned → Ready → Sent → Paid / Cancelled
- 転記先は `accounting`

案内: `apps/erp/app/modules/invoicing/AGENTS.md`

### `service`

サービスジョブ、顧客資産（インストールベース）、ディスパッチ盤。RMA やレンタル行とつながる。

- 補償: Billable / Warranty / Contract
- 状態遷移: `packages/utils/src/service-job.ts`

案内: `apps/erp/app/modules/service/AGENTS.md`

## 購買と在庫

### `purchasing`

発注、購買依頼、仕入先、仕入先見積、RFQ、返品、購買計画、借手リース（ASC 842）。

発注の流れの例: Draft → Planned → Needs Approval → To Review → To Receive → … → Completed。Rejected / Closed もある。

案内: `apps/erp/app/modules/purchasing/AGENTS.md`

### `inventory`

拠点と保管単位ごとの在庫。入荷、出荷、移動、ピッキング、かんばん、棚卸、シリアル / バッチ、トレーサビリティ、保管ルール。

- 入荷時の検査保留
- 訂正は反対仕訳的な元帳行
- 転記済み入荷から Put Away

案内: `apps/erp/app/modules/inventory/AGENTS.md`

## 品目と製造

### `items`

品目マスタ（部品、材料、工具、消耗品、サービス）、製造方法（BOM / BOP）、単位、材料特性、計画、仕入先品番、コンフィギュレータ、後継品、変更通知。

- 製造方法は Draft / Active / Archived。Active はその場で書き換えない
- 変更通知の種別: Version / Revision / Replacement Part / New Part

案内: `apps/erp/app/modules/items/AGENTS.md`

### `production`

ジョブ（作業指示）、オペレーションと材料、バッチ、スケジュール、MRP / 計画オーダー、需要予測、手順 / 組立指示、製造記録。

ジョブ状態の例: Draft → Planned → Ready（画面上は Released）→ In Progress → Paused → Completed → Closed。Cancelled もある。Planned は MRP の供給側です。

案内: `apps/erp/app/modules/production/AGENTS.md`  
計画エンジン: `packages/planning`

### `resources`

拠点、ワークセンター、工程、能力、協力会社、保全、故障モード、訓練。

保全ディスパッチがオフラインになると、そのワークセンターは使えなくなります。

案内: `apps/erp/app/modules/resources/AGENTS.md`

## 品質

### `quality`

イシュー（NCR）、処置、検査計画 / ロット、ゲージと校正、品質文書、リスク登録。

- 閉じたイシューはロックされる
- 検査ロット: Passed / Failed / Partial / Cancelled
- 入荷ロットは入荷保留と結びつく
- ジョブオペレーションのロット判定は MES 側

案内: `apps/erp/app/modules/quality/AGENTS.md`

## 会計とプロジェクト

### `accounting`

勘定科目、仕訳、期間締め、通貨、ディメンション、財務諸表、固定資産、税、収益認識、リース実行、内部取引、会計カットオーバー。

- 仕訳: Draft → Posted → Reversed
- カットオーバーは開始残高仕訳で開く
- 会計が無効な会社では、関連する転記がゲートされる

案内: `apps/erp/app/modules/accounting/AGENTS.md`

### `projects`

プロジェクト / WBS、チャージ番号、プロジェクト元帳、タイムシート、プロジェクト在庫、契約 / 政府向け請求。

- 原価処理: Statistical / Expense / Contract WIP / Capitalize
- ペグ: Soft / Hard / Manual
- タイムシートは `people` ではなくここ

案内: `apps/erp/app/modules/projects/AGENTS.md`

## 人と権限

### `people`

従業員の職務、部門、シフト、休日、タイムカード、連絡先、属性。身元と RBAC は `users`。

シフトなどの変更は再スケジュール通知につながります。

案内: `apps/erp/app/modules/people/AGENTS.md`

### `users`

招待、従業員タイプ、権限、グループ、コンソールオペレーターと PIN、ITAR 関連。モジュール直下の `AGENTS.md` はありません。権限の読み方は `packages/auth/AGENTS.md` と `packages/database/src/access/` です。

## 横断

### `settings`

会社、子会社、`companySettings`、テンプレート、採番、カスタムフィールド、連携、API キー、印刷、監査、課金、バックアップ。

案内: `apps/erp/app/modules/settings/AGENTS.md`

### `documents`

会社の文書ライブラリ、アップロード、3D CAD。モジュール `AGENTS.md` はありません。最適化は assembler に依頼します。

### `shared`

文書変換、メモ / タグ、保存ビュー、販売ルールと保管ルール、CSV 取込、計画期間、ポータル、転記ヘルパー、共有 enum。単一の業務ドメインではありません。

### `workflows`

顧客が組み立てる自動化の UI（ビルダー、版、公開、実行履歴）。エンジンは `@carbon/ee` の workflows と `packages/jobs/src/workflows/` です。DB マイグレーションの “workflow” 規約や、品質イシューの業務フローとは別物です。

案内: `apps/erp/app/modules/workflows/AGENTS.md`

### `agent`

ERP 内の AI アシスタント。文書検索と読み取り。計画によるゲートとレート制限があります。ここの `AGENTS.md` は主に AI SDK の使い方です。

## モジュールを読む順番

コードを追うときは、次の順が分かりやすいです。

1. `{module}/AGENTS.md`（あれば）
2. `{module}.models.ts` で入力の形
3. `{module}.server.ts` で公開操作
4. `{module}.service.ts` で実際の書き込み
5. `packages/database/src/lifecycle/` で状態機械
6. `tests/integration/` の同じモジュール名

## 次に読む

- 業務の流れ: [07-domain-flows.md](./07-domain-flows.md)
