# 01. Carbon とは何か

Carbon は、製造業向けの **ERP / MRP / MES / QMS** を一つのシステムにまとめたオープンコア製品です。計画、現場実行、品質、原価、会計が、同期ジョブでつなぐ別製品ではなく、**一つの Postgres データベース**を共有します。

公式の言い方では “Build hardware at the speed of software” です。対象は、複雑な組立、受託製造、コンフィギュア・トゥ・オーダー、多品種少量です。

根拠: [`README.md`](../README.md)

## 何を一つのデータモデルで扱うか

| 領域 | 内容 |
| --- | --- |
| ERP（在庫と原価） | 見積、受注、購買、在庫、請求、実際のジョブ原価 |
| MRP（計画） | 需要と供給、版管理された BOM と工程、有限能力スケジューリング |
| MES（実行） | デジタル・トラベラー、作業者端末、3D 作業指示、バーコード、工数 |
| QMS（品質） | 検査、FAI、不適合、CAPA、校正、リスク |
| トレーサビリティ | ロットとシリアルの前方・後方系図 |
| エンジニアリング | 多階層 BOM、リビジョン、変更指示、後継品、製品コンフィギュレータ |
| 会計 | 総勘定元帳、仕訳、複数法人、複数通貨、会計連携 |
| ワークフロー | トリガーとアクションによる自動化、実行履歴 |
| 保全と資産 | 定期保全、固定資産、かんばん補充 |
| API / Webhook / MCP | 型付き REST、イベント駆動 Webhook、権限を見る MCP サーバー |
| カスタムフィールド | コア・スキーマを変えずにレコードを拡張 |
| 連携 | Onshape、SolidWorks、Paperless Parts、Linear、Jira、Slack、Ramp、Stripe、Zebra など |

ロードマップ: https://github.com/orgs/crbnos/projects/1/views/1

## 誰が使うか

- **事務所（ERP）**: 営業、購買、計画、品質、経理、設定
- **現場（MES）**: 機械の横のタブレットやキオスクで作業するオペレーター
- **顧客・仕入先ポータル**: 限定された権限のポータルアカウント
- **外部システムと AI**: HTTP API、Data API、MCP、Webhook

Academy アプリは研修用の動画レッスン置き場です。製品の柱は ERP と MES です。

## 入手方法

| 形態 | 内容 |
| --- | --- |
| Carbon Cloud | マネージドのアプリ、DB、更新、バックアップ。https://app.carbon.ms |
| セルフホスト | VPC、オンプレ、エアギャップ。https://carbon.ms/self-hosted |
| ソースから開発 | このリポジトリ。手順は [09-development.md](./09-development.md) |

## 技術的な特徴

- DB、アプリ、API が生成された型を共有する
- Postgres の行レベルセキュリティ（RLS）と会社スコープ
- 従業員・顧客・仕入先に対するロールベース / 属性ベースの権限
- リアルタイム購読
- アプリ、API、MCP で同じ権限
- 製造オペレーションの依存グラフ
- STEP 変換と組立動作計画のための Rust ジオメトリサービス

## 次に読む

- 仕組み: [02-architecture.md](./02-architecture.md)
- リポジトリ: [03-repository.md](./03-repository.md)
- 通常の MES との違い: [14-mes-and-carbon.md](./14-mes-and-carbon.md)
