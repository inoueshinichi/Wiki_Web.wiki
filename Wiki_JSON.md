# JSONの仕様
+ Content-Type: application/json
+ 文字エンコード: `utf-8`, `utf-16`, `utf-32` のいずれか
+ 仕様上, UTF-8, UTF-16, UTF-32のいずれかでエンコードするため, 最初の4バイトを解析すれば自動でエンコーディングできる.
+ `charset=utf-8`で文字エンコードを直接指定可能

## コールドスタンダード
+ `application/json; charset=utf-8`

