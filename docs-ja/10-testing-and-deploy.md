# 10. テストとデプロイ

## テストの層

| 層 | 場所 | 何を見るか |
| --- | --- | --- |
| 単体 | 各パッケージの `*.test.ts` | 純粋関数、状態、権限の判定など |
| 結合（アプリ） | `tests/integration/` | 実 Postgres / PostgREST に対するアプリコード |
| 結合（SQL） | `tests/integration/sql/` | RLS、トリガー、SQL 関数 |
| E2E | `tests/e2e/` | ビルド済み ERP / MES をブラウザで操作 |
| 適合 | `ci/checks/`（`@carbon/checks`） | 規約違反、ライセンスヘッダ、危険な書き込み |

単体の入口:

```bash
pnpm run test
cd packages/database && pnpm exec vitest list
```

結合と E2E:

```bash
pnpm --filter @carbon/tests integration
pnpm --filter @carbon/tests e2e
pnpm --filter @carbon/tests e2e --changed-since origin/main
```

機能の振る舞いは、まず `vitest list` のテスト名を読む、というのがこのリポジトリの方針です。

pre-commit（`scripts/git-hooks/pre-commit`）は、`apps/` または `packages/` の `.ts` / `.tsx` / `.sql` がステージされているとき、CI と同じ適合ゲートを走らせます。新しい違反はコミットを止めます。ベースラインを広げて通すのではなく、コードを直します。

データセット検査とバックアップ検査は、生きているローカルスキーマを読みます。先に `pnpm db:migrate` します。データベースを作り直して試すのは、ユーザーの指示があるまで待ちます。

## CI

GitHub Actions が typecheck、テスト、マイグレーション、デプロイを担当します。ワークフローは `.github/workflows/` です。公式 docs サイトのビルドは PR では走らず、手動または夜間です。

## デプロイ

| 形態 | 内容 |
| --- | --- |
| Carbon Cloud | SST（`sst.config.ts`）で AWS。ECS 上の ERP / MES など |
| セルフホスト | Docker。参考実装は `contrib/deploying/simple-docker-caddy/`（Swarm + Caddy） |
| イメージ | ルート `Dockerfile`。`APP=erp` または `mes` |

セルフホストでも、アプリ、API、MCP は同じ権限モデルです。API キーと MCP をセルフホストで使う場合のライセンス条件は README と [11-licensing.md](./11-licensing.md) を見てください。

本番の DB マイグレーションは、`packages/database/supabase/` の変更に応じて CI が扱います。ローカルで本番 DB を直接いじる手順ではありません。

## 次に読む

- ライセンス: [11-licensing.md](./11-licensing.md)
