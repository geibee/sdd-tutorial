# Main Steps

SDD + CI + AIエージェントハーネスを段階的に構築するメインルートです。

Step 0〜20 は、人間がCI結果を読みながら修正する前提の SDD + CI を作ります。Step 21〜30 は、同じCIをAIエージェントが読める形に整え、自走できるハーネスへ拡張します。

## Phase 1: SDD + CI

| 範囲 | 内容 | ゴール |
|---|---|---|
| Step 0〜3 | 環境構築、Hello World API、DB、マイグレーション | 最小APIとDBが動く |
| Step 4〜8 | フォーマッター、リンター、在庫ロットAPI、PBT | 最初の業務APIをCIで検証できる |
| Step 9〜11 | カバレッジ、gitleaks、SCA、SAST | 品質ゲートを追加する |
| Step 12〜18 | 販売案件、査定、契約、予約、委託 | ドメイン全体を実装する |
| Step 18b〜20 | 認証、ダッシュボード、DAST | 実運用寄りの検証を追加する |

## Phase 2: AI Agent Harness

| 範囲 | 内容 | ゴール |
|---|---|---|
| Step 21〜26 | SARIF、ミューテーションテスト、ArchUnit、Pact、SBOM、Renovate | CI結果をエージェントが扱いやすい形にする |
| Step 27〜28 | OpenTelemetry、AGENTS.md自動更新 | エージェントの観測と学習を可能にする |
| Step 29〜30 | マルチエージェント、RALPHループ | PRD完了まで自律反復する |

## Step一覧

| Step | 内容 |
|---|---|
| [Step 0](./step00.md) | 環境構築 |
| [Step 1](./step01.md) | Hello World API、横断ミドルウェア、verify 機構 |
| [Step 2](./step02.md) | docker-compose構築（PostgreSQL） |
| [Step 3](./step03.md) | マイグレーション導入（DbUp / Flyway） |
| [Step 4](./step04.md) | フォーマッター導入 |
| [Step 5](./step05.md) | リンター導入 |
| [Step 6](./step06.md) | 在庫ロットの型定義 |
| [Step 7](./step07.md) | 在庫ロットの集約API完全パッケージ + DB永続化 |
| [Step 8](./step08.md) | PBT導入（在庫ロットの状態遷移） |
| [Step 9](./step09.md) | テストカバレッジ |
| [Step 10](./step10.md) | gitleaks + SCA |
| [Step 11](./step11.md) | SAST（Kotlinのみ） |
| [Step 12](./step12.md) | 直接販売案件 + 価格査定 + 販売契約の型定義 |
| [Step 13](./step13.md) | マイグレーション追加（販売案件・査定・契約テーブル） |
| [Step 14](./step14.md) | 直接販売案件の集約API完全パッケージ + URL 集約規約 |
| [Step 15](./step15.md) | 価格査定・販売契約のAPI実装 |
| [Step 16](./step16.md) | 予約・委託販売案件の型定義 |
| [Step 17](./step17.md) | マイグレーション追加（予約・委託テーブル） |
| [Step 18](./step18.md) | 予約・委託・品目変換のAPI実装 |
| [Step 18b](./step18b.md) | 認証 ON 化 + 開発者向け補助エンドポイント |
| [Step 19](./step19.md) | 品質ダッシュボード構築 |
| [Step 20](./step20.md) | DAST（OWASP ZAP） |
| [Step 21](./step21.md) | SARIF統一出力 |
| [Step 22](./step22.md) | ミューテーションテスト |
| [Step 23](./step23.md) | アーキテクチャ適合性検査（ArchUnit） |
| [Step 24](./step24.md) | APIコントラクトテスト（Pact） |
| [Step 25](./step25.md) | SBOM生成（CycloneDX） |
| [Step 26](./step26.md) | 依存関係自動更新（Renovate） |
| [Step 27](./step27.md) | OpenTelemetryエージェントトレース |
| [Step 28](./step28.md) | AGENTS.md自動更新 + security-review 統合 |
| [Step 29](./step29.md) | マルチエージェントオーケストレーター |
| [Step 30](./step30.md) | 完全自律RALPHループ |

## 関連ルート

- [02-advanced-steps/](../02-advanced-steps/): Spring Boot が業務システムに提供する機能の代替実装
- [02-batch-steps/](../02-batch-steps/): Spring Batch が提供するバッチ機能の代替実装
