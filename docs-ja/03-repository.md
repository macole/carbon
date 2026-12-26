# 03. リポジトリ構成

Carbon は **pnpm workspaces + Turborepo** のモノレポです。Rust 側は Cargo workspace です。

## トップレベル

```
carbon
├── apps/                 # ERP, MES, Academy, Starter, Assembler
├── packages/             # 共有 TypeScript パッケージ（31 ディレクトリ）
├── crates/               # Assembler 用 Rust クレート
├── docs/                 # 公式ドキュメントサイト（Fumadocs）
├── docs/content/         # @carbon/content（MDX と用語集）
├── tests/                # 結合テストと E2E（@carbon/tests）
├── ci/                   # デプロイと @carbon/checks
├── contrib/              # セルフホスト例、API 利用例
├── scripts/              # 型生成、MCP 生成、git hooks など
├── .claude/rules/        # サブシステム規約
├── .claude/skills/       # エージェント用スキル
├── docs-ja/              # この日本語案内
├── AGENTS.md             # リポジトリ全体のエージェント規約
├── README.md
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── sst.config.ts
└── Dockerfile
```

`README.md` のモノレポ図は `apps` / `packages` / `crates` / `docs` だけを描いています。実際の workspace には `tests/`、`ci/`、`contrib/` も含まれます（`pnpm-workspace.yaml`）。

## `apps/`

| ディレクトリ | 役割 |
| --- | --- |
| `erp` | 事務所向け ERP。業務モジュールの本体 |
| `mes` | 現場向け MES |
| `academy` | 研修アプリ |
| `starter` | Carbon API の上に載せるサンプルアプリ |
| `assembler` | Rust のジオメトリ HTTP サービス |

## `packages/`

31 個あります。一覧と役割は [05-packages.md](./05-packages.md) です。

workspace 上のパッケージ名でも、置き場所が `packages/` 以外のものがあります。

| 名前 | 場所 |
| --- | --- |
| `@carbon/checks` | `ci/checks/` |
| `@carbon/content` | `docs/content/` |
| `@carbon/tests` | `tests/` |

## `crates/`

| クレート | 役割 |
| --- | --- |
| `converter` | CAD 変換 |
| `planner` | 組立動作計画 |
| `collision` | 衝突判定（FCL） |
| `occt-bridge` | OpenCASCADE 連携 |
| `draco-bridge` | Draco メッシュ圧縮 |
| `optimize` | モデル最適化 |
| `thumbnail` | サムネイル |

## ERP モジュールの標準形

```
apps/erp/app/modules/{module}/
├── {module}.server.ts    # defineServiceFn の操作（モジュール API）
├── {module}.service.ts   # building block（サーバー専用）
├── {module}.models.ts    # zod バリデータ
├── {module}.utils.ts     # ブラウザでも使える補助（任意）
└── ui/                   # 画面部品
```

barrel の `index.ts` は置きません。ルートは `authorize(request)` のあと、定義元のファイルから import します。

MES はより薄く、サービスは `apps/mes/app/services/`、部品は `apps/mes/app/components/` です。

## インポート別名

| 別名 | 意味 |
| --- | --- |
| `~/*` | ERP などアプリ内コード（`./app/*`） |
| `#/*` | MES のアプリ内コード |
| `@carbon/*` | workspace パッケージ |
| `@mes/*` | `tests/` から MES を読むとき |

`@carbon/utils` に barrel はありません。`@carbon/utils/<module>` で読みます。`@carbon/utils` は `@carbon/database` に依存し、逆方向は禁止です。

## 知識の置き場所

リポジトリの方針は「実行されるものが真実」です。

| 種類 | 場所 | 役割 |
| --- | --- | --- |
| コード・スキーマ・テスト | 各パッケージ | 振る舞いの正本 |
| モジュール / パッケージ案内 | 近くの `AGENTS.md` | 局所アーキテクチャと検証コマンド |
| 横断規約 | `.claude/rules/` | 日付、DB、フォームなど |
| 公式製品ドキュメント | `docs/content/` | 利用者向け Guides / Reference |
| このフォルダ | `docs-ja/` | 日本語でのコードベース案内 |

`.ai/` は gitignore されており、仕様や計画の置き場です。CI は ready な PR への追加を拒否します。

## 次に読む

- アプリ: [04-apps.md](./04-apps.md)
- 調べものの入口: [13-source-map.md](./13-source-map.md)
