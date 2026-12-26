# 07. 業務の流れ

Carbon では、販売、購買、製造、在庫、品質、会計が同じ品目とジョブを見ます。ここではコードを読むときの地図として、代表的な流れを示します。画面の正確なラベルは公式 Guides を優先してください。

公式の流れの例: `docs/content/guides/` の `quote-to-cash`、`rfq-to-po`、`job-finish-close`、`receive-and-bill`、`ship` など。

## 見積から入金まで

```mermaid
flowchart LR
  RFQ[顧客 RFQ] --> Quote[見積]
  Quote --> SO[受注]
  SO --> Job[製造ジョブ]
  SO --> Ship[出荷]
  Job --> Ship
  Ship --> Inv[売上請求]
  Inv --> Pay[入金]
```

関係するモジュール: `sales` → `production` / `inventory` → `invoicing` → `accounting`

- 見積の受諾後、受注へ変換する
- 受注行は製造ジョブや出荷とつながる
- 出荷後に請求し、入金を消し込む

## 購買から支払まで

```mermaid
flowchart LR
  Need[所要 / 依頼] --> RFQ[仕入先 RFQ]
  RFQ --> PO[発注]
  PO --> Rcv[入荷]
  Rcv --> PI[仕入請求]
  PI --> Pay[支払]
```

関係するモジュール: `purchasing` → `inventory` → `invoicing` → `accounting`

入荷時に検査ロットが立つ品目では、品質保留が在庫の可用性に影響します。

## 製造ジョブ

```mermaid
flowchart TB
  Method[製造方法 BOM / BOP] --> Job[ジョブ]
  Plan[MRP / 計画オーダー] --> Job
  Job --> Release[リリース]
  Release --> MES[MES でオペレーション実行]
  MES --> Issue[材料出庫]
  MES --> Time[工数 / 機械時間]
  MES --> QC[工程検査]
  MES --> Complete[完了入庫]
  Complete --> Cost[ジョブ原価]
```

- 製造方法の Active 版が、ジョブの材料と工程の元になる
- 現場の開始・完了・スクラップは MES から ERP posting へ行く
- 完了した数量は在庫と原価に載る

## 品質

検査計画は品目や工程に付き、ロットとして実行されます。不合格はイシュー（NCR）になり、処置、手直し、スクラップ、サプライヤ是正へ進みます。閉じたイシューはロックされます。

関係する場所:

- ERP: `apps/erp/app/modules/quality/`
- MES: 検査とイシューの現場操作
- 共有判定: `packages/database/src/quality.ts`

## トレーサビリティ

ロット管理またはシリアル管理の品目は、入荷、出庫、完成、出荷を通じて追跡エンティティになります。前方は「このロットはどこへ行ったか」、後方は「この完成品はどの材料から来たか」です。

在庫元帳と追跡エンティティは `inventory` が中心です。

## 計画

`@carbon/planning` が MRP と有限能力スケジュールを担当します。需要は受注、予測、安全在庫などから来て、供給は在庫、発注、ジョブ、計画オーダーです。計画オーダーを確定すると、購買や製造の実行レコードへつながります。

## 会計への載り方

業務文書の転記が仕訳を作ります。会計が有効な会社では、カットオーバー後に自動仕訳が Posted になります。WIP はテーブル上の残高というより、製造イベントに応じて元帳へ載る原価です。詳細は `accounting` の `AGENTS.md` と公式 Reference を見てください。一般的な ERP の説明を当てはめないでください。

## プロジェクトとサービス

- プロジェクト製造では、チャージ番号が発注、ジョブ、請求を横断する（`projects`）
- フィールドサービスでは、顧客資産とサービスジョブが中心（`service`）。RMA からサービスジョブが開くことがある

## 次に読む

- プラットフォーム: [08-platform.md](./08-platform.md)
- 用語: [12-glossary.md](./12-glossary.md)
