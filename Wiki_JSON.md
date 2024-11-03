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

## JSONで日時を指定する方法
+ 開発者側でルールを作って変換して格納
```
e.g. Unix時間(タイムゾーンを扱えない)
2009年2月14日8時31分30秒 -> 1234567890

e.g. JSのDateクラスのtoString()メソッドの出力
タイムゾーンを扱える. 
※ 処理系によって出力が変わるかもしれない

"Mon Nov 01 2010 05:43:35 GTM+0900"

e.g. ISO8601フォーマット
"2010-11-01T05:43:35+9:00"
```
