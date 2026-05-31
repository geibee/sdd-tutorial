# SDD Concepts

このドキュメントは、このリポジトリで使う SDD、SSoT、日本語DSL、型による状態遷移表現を説明します。

## SDD

SDD は Specification-Driven Development の略です。

このリポジトリでは、業務仕様を日本語DSLとして表現し、それを実装・テスト・CIの起点にする開発スタイルを指します。

## SSoT

SSoT は Single Source of Truth の略です。

ここでは、日本語DSLを仕様の唯一の正とし、実装やテストはそこから導出されるものとして扱います。人間はDSLをレビューし、AIはDSLをもとにコードやテストを生成し、CIが成果物を検証します。

## 日本語DSL

DSLは `data` と `behavior` を中心に記述します。

```text
data 在庫ロット = 製造中ロット OR 製造完了ロット OR 出荷指示済みロット OR 出荷完了ロット

behavior 製造完了を指示する = 製造中ロット AND 製造完了日 -> 製造完了ロット OR 製造完了指示エラー
```

## `data`

`data` は業務上のデータ構造を表します。

- `OR` は直和型、列挙、状態バリエーションを表す
- `AND` は複数の属性や構成要素を持つことを表す
- `List<T>` は複数の値を扱うことを表す
- `Optional<T>` は存在しない可能性を明示する

例:

```text
data ロット番号 = ロット番号年度 AND ロット番号保管場所 AND ロット番号連番
data 在庫ロット = 製造中ロット OR 製造完了ロット OR 出荷指示済みロット OR 出荷完了ロット
```

## `behavior`

`behavior` は業務操作と状態遷移を表します。

```text
behavior 出荷を指示する = 製造完了ロット AND 出荷期限日 -> 出荷指示済みロット OR 出荷指示エラー
```

この例では、入力が `製造完了ロット` と `出荷期限日` で、成功時は `出荷指示済みロット`、失敗時は `出荷指示エラー` になります。

## 状態をフラグではなく型で分ける

状態を `status` フラグだけで表すと、実行時まで不正な操作が混ざる余地があります。

型で状態を分けると、例えば `製造中ロット` に対して `出荷完了を指示する` 関数を呼ぶ設計そのものを避けられます。

F# では判別共用体、Kotlin では sealed class / sealed interface を使って表現します。

## DSLから関数シグネチャを導く

`behavior` は関数シグネチャに対応します。

```text
behavior 製造完了を指示する = 製造中ロット AND 製造完了日 -> 製造完了ロット OR 製造完了指示エラー
```

F# のイメージ:

```fsharp
val completeManufacturing :
    ManufacturingLot -> ManufacturingCompletedDate -> Result<ManufacturedLot, ManufacturingCompletionError>
```

Kotlin のイメージ:

```kotlin
fun completeManufacturing(
    lot: ManufacturingLot,
    date: ManufacturingCompletedDate
): Either<ManufacturingCompletionError, ManufacturedLot>
```

詳細な変換ルールは [../dsl-conversion-rules.md](../dsl-conversion-rules.md) を参照してください。
