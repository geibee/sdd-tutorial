# F# vs Kotlin

このドキュメントは、同じ日本語DSLを F# / Kotlin で実装する場合の比較をまとめます。

## 結論

| 重視するもの | おすすめ |
|---|---|
| DSLとの一致、型安全性、不正状態の排除 | F# |
| 組織導入、品質可視化、JVMエコシステム | Kotlin |
| AI生成コードの検証基盤を作りたい | どちらでも可。比較目的なら両方 |

## 比較サマリ

| 観点 | F# | Kotlin |
|---|---|---|
| DSLとの構造的一致 | DSLがほぼ1:1で型に変換される | sealed class + data classで表現可能だがやや冗長 |
| 不正な状態の排除 | 判別共用体 + 網羅的パターンマッチ + 不変デフォルト | sealed class + when式。Arrow等でResult/Either活用 |
| ビルド速度 | クリーン5〜15秒、インクリメンタル1〜5秒を目安に評価 | KtorならSpring Bootより軽く、15〜30秒程度を目安に評価 |
| SAST | F#向けの選択肢は弱い。型設計で代替する部分が大きい | SonarQube公式対応 |
| 複雑度メトリクス | scc + FSharpLintで簡易チェック | detekt + SonarQube |
| 品質ダッシュボード | CI出力をGrafana等へ流す自前構築が中心 | SonarQubeで導入しやすい |
| エコシステム | .NET / ASP.NET Core / NuGet は成熟 | JVM / Ktor / Gradle / Maven は選択肢が多い |
| 日本語情報・採用実績 | 少ない | 多い |

## F# が向いている場合

F# は、DSLとの構造的一致や、不正状態の排除を重視する場合に向いています。

- 判別共用体で状態を自然に表現できる
- パターンマッチで網羅性を確認しやすい
- 不変データ構造を標準的に扱いやすい
- ドメインモデルを型として表現しやすい

一方で、SASTや品質ダッシュボードなどの周辺ツールはKotlinより弱く、組織的な品質可視化には工夫が必要です。

## Kotlin が向いている場合

Kotlin は、組織導入のしやすさ、JVMエコシステム、品質ツールとの親和性を重視する場合に向いています。

- sealed class / data class で状態を表現できる
- Gradle、Ktor、Exposed、Flywayなどの選択肢が豊富
- detekt、SonarQube、JaCoCoなど品質可視化の手段が多い
- 日本語情報や採用実績が多い

一方で、F#よりは型による表現が冗長になりやすく、型で防げない部分をPBTや品質ゲートで補う必要があります。

## トレードオフの構造

- F#: 型安全性が高いので、そもそもバグや複雑さが生まれにくい。ただしツールで品質を証明する選択肢は少ない
- Kotlin: 型安全性はF#より弱い部分があるが、ツールで品質を計測・可視化しやすい。組織的に品質を管理しやすい

## ツールチェーン

| 観点 | F# | Kotlin |
|---|---|---|
| Webフレームワーク | Giraffe（ASP.NET Core上） | Ktor |
| ビルド | `dotnet build` | Gradle（Kotlin DSL） |
| DB接続 | Donald + Npgsql | Exposed |
| マイグレーション | DbUp | Flyway |
| フォーマッター | Fantomas | ktfmt |
| リンター | FSharpLint | detekt |
| PBT | FsCheck.Xunit | Kotest Property Testing |
| カバレッジ | coverlet | JaCoCo |
| SCA | `dotnet list package --vulnerable` + Trivy | Trivy |
| SAST | 選択肢が少ない | SonarQube |
| DAST | OWASP ZAP | OWASP ZAP |
