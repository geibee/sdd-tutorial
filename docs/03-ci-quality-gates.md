# CI and Quality Gates

このドキュメントは、CIと品質ゲートの方針をまとめます。

## CIの考え方

AIが生成したコードは、レビューだけではなくCIで機械的に検証します。

主な検証対象:

- ビルドが通ること
- フォーマットが統一されていること
- リンター警告がないこと
- PBTが通ること
- テストカバレッジが出力されること
- 既知脆弱性がないこと
- シークレットが混入していないこと
- APIがOpenAPI仕様と一致していること
- DASTで新規警告が出ないこと

## verify セクション

`./ci.sh` の末尾に verify セクションを設け、APIを起動して `curl` で動作確認します。

各 step の完了条件には、以下を必ず含めます。

> このステップで追加した完了条件を `ci.sh` の verify セクションに追加し、`./ci.sh` が exit 0 で終わること。

これにより、ステップが完了済みになっていても実装が抜けているケースを、次のCIで検出できます。

## 集約API完全パッケージ

Step 7 / 14 / 15 / 18 で集約APIを実装するときは、次の項目をまとめて入れます。

1. Mutation（状態遷移）
2. 詳細 GET
3. 一覧 GET
4. 楽観ロック
5. `application/problem+json`
6. OpenAPI 完全記述
7. `ci.sh` verify への追記
8. 販売案件系のURL集約規約

## PBT

PBT (Property-Based Testing) は、個別の例だけでなく、「どんな入力でも満たすべき性質」を検証するテスト手法です。

| 言語 | PBTライブラリ |
|---|---|
| F# | FsCheck.Xunit |
| Kotlin | Kotest Property Testing |

例:

- 製造中ロットは、製造完了を経由してからでなければ出荷指示できない
- 査定前の販売案件に契約を締結すると必ずエラーになる
- 委託指定解除後は委託指定前に戻る

CIへの組み込み例:

```bash
# F#
dotnet test --filter "Category=PBT"

# Kotlin
gradle test --tests "*PropertyTest*"
```

## ツール一覧

| カテゴリ | ツール名 | 役割 |
|---|---|---|
| フォーマッター | Fantomas / ktfmt | コードの見た目を自動統一する |
| リンター | FSharpLint / detekt | コード品質上の問題を検出する |
| PBT | FsCheck.Xunit / Kotest Property | 業務ルールの性質をランダム入力で検証する |
| カバレッジ | coverlet / JaCoCo | テストで実行されたコードの割合を計測する |
| シークレット検出 | gitleaks | パスワードやAPIキーの混入を検出する |
| SCA | Trivy | 依存ライブラリの既知脆弱性を検出する |
| SAST | SonarQube | 静的解析で脆弱性やコードスメルを検出する |
| DAST | OWASP ZAP | 実際に動いているAPIに攻撃を模擬する |
| マイグレーション | DbUp / Flyway | DBスキーマ変更をSQLファイルで管理する |
| ダッシュボード | Grafana / SonarQube | 品質メトリクスを可視化する |
| SARIF統一 | Sarif.Multitool | 複数ツールの結果を1ファイルにまとめる |
| ミューテーションテスト | Stryker.NET / PITest | テストの厳しさを測る |
| アーキテクチャテスト | ArchUnitNET / ArchUnit | レイヤ依存ルールを強制する |
| コントラクトテスト | PactNet / pact-jvm | API消費者と提供者の契約を検証する |
| SBOM | CycloneDX | 依存ライブラリの部品表を生成する |
| 依存自動更新 | Renovate | 依存ライブラリの更新候補を検出する |

## CI構成例

F#:

```bash
dotnet run --project tools/Migrator
dotnet build --warnaserror
dotnet fantomas --check .
dotnet tool run fsharplint lint src/
dotnet test --filter "Category=PBT" --collect:"XPlat Code Coverage"
trivy fs --scanners vuln .
gitleaks detect
```

Kotlin:

```bash
gradle flywayMigrate
gradle build
gradle detekt
gradle ktfmtCheck
gradle test jacocoTestReport
sonar-scanner
trivy fs --scanners vuln .
gitleaks detect
```
