# Roadmap

このドキュメントは、Step 0〜30 の全体像をまとめます。詳細な作業手順は [../01-steps/README.md](../01-steps/README.md) と各 step ファイルを参照してください。

## Phase 1: SDD + CI

人間がCI結果を読みながら修正する前提で、日本語DSLからAPI・DB・テスト・品質ゲートを積み上げます。

### Section 1: 在庫ロット

| Step | 内容 | 詳細 |
|---|---|---|
| 0 | 環境構築 | [step00.md](../01-steps/step00.md) |
| 1 | Hello World API + 横断ミドルウェア + verify 機構 | [step01.md](../01-steps/step01.md) |
| 2 | docker-compose構築（PostgreSQL） | [step02.md](../01-steps/step02.md) |
| 3 | マイグレーション導入（DbUp / Flyway） | [step03.md](../01-steps/step03.md) |
| 4 | フォーマッター導入 | [step04.md](../01-steps/step04.md) |
| 5 | リンター導入 | [step05.md](../01-steps/step05.md) |
| 6 | 在庫ロットの型定義 | [step06.md](../01-steps/step06.md) |
| 7 | 在庫ロットの集約API完全パッケージ + DB永続化 | [step07.md](../01-steps/step07.md) |
| 8 | PBT導入（在庫ロットの状態遷移） | [step08.md](../01-steps/step08.md) |
| 9 | テストカバレッジ | [step09.md](../01-steps/step09.md) |
| 10 | gitleaks + SCA | [step10.md](../01-steps/step10.md) |
| 11 | SAST（Kotlinのみ） | [step11.md](../01-steps/step11.md) |

### Section 2: 直接販売案件

| Step | 内容 | 詳細 |
|---|---|---|
| 12 | 直接販売案件 + 価格査定 + 販売契約の型定義 | [step12.md](../01-steps/step12.md) |
| 13 | マイグレーション追加（販売案件・査定・契約テーブル） | [step13.md](../01-steps/step13.md) |
| 14 | 直接販売案件の集約API完全パッケージ + URL 集約規約 | [step14.md](../01-steps/step14.md) |
| 15 | 価格査定・販売契約のAPI実装 | [step15.md](../01-steps/step15.md) |

### Section 3: 予約・委託・品目変換

| Step | 内容 | 詳細 |
|---|---|---|
| 16 | 予約・委託販売案件の型定義 | [step16.md](../01-steps/step16.md) |
| 17 | マイグレーション追加（予約・委託テーブル） | [step17.md](../01-steps/step17.md) |
| 18 | 予約・委託・品目変換のAPI実装 | [step18.md](../01-steps/step18.md) |
| 18b | 認証 ON 化 + 開発者向け補助エンドポイント | [step18b.md](../01-steps/step18b.md) |
| 19 | 品質ダッシュボード構築 | [step19.md](../01-steps/step19.md) |
| 20 | DAST（OWASP ZAP） | [step20.md](../01-steps/step20.md) |

## Phase 2: AI Agent Harness

Phase 1 のCIを、AIエージェントが読める形式へ整備し、自走するためのハーネスに昇格させます。

| Step | 内容 | 詳細 |
|---|---|---|
| 21 | SARIF統一出力 | [step21.md](../01-steps/step21.md) |
| 22 | ミューテーションテスト | [step22.md](../01-steps/step22.md) |
| 23 | アーキテクチャ適合性検査（ArchUnit） | [step23.md](../01-steps/step23.md) |
| 24 | APIコントラクトテスト（Pact） | [step24.md](../01-steps/step24.md) |
| 25 | SBOM生成（CycloneDX） | [step25.md](../01-steps/step25.md) |
| 26 | 依存関係自動更新（Renovate） | [step26.md](../01-steps/step26.md) |
| 27 | OpenTelemetryエージェントトレース | [step27.md](../01-steps/step27.md) |
| 28 | AGENTS.md自動更新 + security-review 統合 | [step28.md](../01-steps/step28.md) |
| 29 | マルチエージェントオーケストレーター | [step29.md](../01-steps/step29.md) |
| 30 | 完全自律RALPHループ | [step30.md](../01-steps/step30.md) |

## 補助ルート

- [../02-advanced-steps/README.md](../02-advanced-steps/README.md): Spring Boot が業務システムに提供する機能の代替実装
- [../02-batch-steps/README.md](../02-batch-steps/README.md): Spring Batch が提供するバッチ機能の代替実装
