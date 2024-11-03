# JSONの仕様
+ Content-Type: application/json
+ 文字エンコード: `utf-8`, `utf-16`, `utf-32` のいずれか
+ 仕様上, UTF-8, UTF-16, UTF-32のいずれかでエンコードするため, 最初の4バイトを解析すれば自動でエンコーディングできる.
+ `charset=utf-8`で文字エンコードを直接指定可能
+ 明示的にJSONを表現したい場合は, UTLに`url/your/path/to/*.json`と名付けてリソース設計すべき

## コールドスタンダード
+ `application/json; charset=utf-8`

## JSONで利用可能なデータ型
+ オブジェクト: `{ "property": { "first": "Tiny", "second": "Tank" } }`
+ 配列: `[ [10, 10], { "foo": "bar" } ]`
+ 文字列: どのような文字も`\uXXXX`でエスケープできる
+ 数値: 整数(10進数), 浮動小数点数
+ Boolean: true or false
+ null: null(必ず小文字)

