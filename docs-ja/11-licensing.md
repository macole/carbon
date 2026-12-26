# 11. ライセンス

Carbon はオープンコアです。正本はルートの [`LICENSE`](../LICENSE) と [`packages/ee/LICENSE`](../packages/ee/LICENSE) です。

## 区分

| 対象 | ライセンス |
| --- | --- |
| リポジトリの大部分 | GNU Affero General Public License, version 3 only（AGPL-3.0-only） |
| `packages/ee/` 以下の全ファイル | Carbon Commercial License |
| ファイル名に `.ee.` を含むファイル（場所を問わない） | Carbon Commercial License |
| 同梱の第三者コンポーネント | それぞれのライセンス |

例: `ApprovalRuleForm.ee.tsx` は商用側です。

各ソースファイルは先頭の SPDX ヘッダでライセンスを示します。適合チェック `spdx-license-header` が検査します。新しいファイルのヘッダは手打ちせず、`pnpm --filter @carbon/checks license-headers` で付けます。ファイルを `packages/ee/` の内外へ移す、または名前の `.ee.` を足し引きすると、ライセンスとヘッダが変わります。

## 実務上の注意

- AGPL も商用ライセンスも、Carbon の名称やロゴの商標権は与えません
- README によると、API キーと MCP は Cloud の Business / Enterprise に含まれ、セルフホストで使うには商用ライセンスが必要です
- `@carbon/workflows-core` はコミュニティ側（AGPL）の契約パッケージです。ワークフローの実行本体の一部は `@carbon/ee` にあります

公式の説明: https://docs.carbon.ms/docs/platform/licensing

社内利用や再配布の判断は、この案内ではなく LICENSE 本文と、必要なら専門家の確認に従ってください。

## 次に読む

- 用語: [12-glossary.md](./12-glossary.md)
