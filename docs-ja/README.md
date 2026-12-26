# Carbon 日本語ドキュメント

このフォルダは、Carbon リポジトリを日本語で把握するための案内です。公式ドキュメントサイト（`docs/`、https://docs.carbon.ms）とは別物で、製品画面の操作手順ではなく、**コードベースとシステムの全体像**を説明します。

記述の根拠は、現行のソース、`README.md`、ルート `AGENTS.md`、各パッケージ / モジュールの `AGENTS.md` です。ガイドとコードが食い違う場合はコードが正しい、というリポジトリの方針に合わせています。

## 読み方

初めて読む場合は、上から順に進めてください。

| 順 | 文書 | 内容 |
| --- | --- | --- |
| 1 | [01-overview.md](./01-overview.md) | Carbon とは何か、製品の範囲、入手方法 |
| 2 | [02-architecture.md](./02-architecture.md) | リクエストの流れ、1つの Postgres、ジョブ |
| 3 | [03-repository.md](./03-repository.md) | モノレポのディレクトリ構成 |
| 4 | [04-apps.md](./04-apps.md) | ERP / MES / Academy / Starter / Assembler |
| 5 | [05-packages.md](./05-packages.md) | 共有パッケージ一覧 |
| 6 | [06-erp-modules.md](./06-erp-modules.md) | ERP の業務モジュール |
| 7 | [07-domain-flows.md](./07-domain-flows.md) | 受注から出荷、購買、製造、品質までの流れ |
| 8 | [08-platform.md](./08-platform.md) | DB、認証、API、ジョブ、リアルタイム |
| 9 | [09-development.md](./09-development.md) | ローカル開発、コマンド、Windows |
| 10 | [10-testing-and-deploy.md](./10-testing-and-deploy.md) | テスト層とデプロイ |
| 11 | [11-licensing.md](./11-licensing.md) | AGPL と商用ライセンス |
| 12 | [12-glossary.md](./12-glossary.md) | 用語集 |
| 13 | [13-source-map.md](./13-source-map.md) | 調べたいときの入口ファイル |
| 14 | [14-mes-and-carbon.md](./14-mes-and-carbon.md) | 通常の MES と Carbon の違い |

## 関連する既存資料

- 英語の製品 README: [`README.md`](../README.md)
- 日本語の製品 README: [`README.ja.md`](../README.ja.md)（英語版より古い箇所があります）
- Windows 11 での起動手順: [`windows_setup.md`](../windows_setup.md)
- エージェント向け規約: [`AGENTS.md`](../AGENTS.md)
- 公式ドキュメント: https://docs.carbon.ms
- UI の日本語カタログ: `packages/locale/locales/ja/erp.po` と `mes.po`

## このフォルダの位置づけ

- 公式の Fumadocs サイトには載せていません。
- 画面の操作マニュアルではありません。操作の物語は公式 Guides、項目定義は公式 Reference を見てください。
- 数値やパスは作成時点のリポジトリに合わせています。マイグレーション数などは時間とともに増えます。
