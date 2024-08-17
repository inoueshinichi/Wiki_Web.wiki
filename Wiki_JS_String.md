# JSの文字列(String)

## 参考
+
+

## 長さチェック
+ JSの文字コードはUTF-16 (2バイト)
+ サロゲートペア(4バイト)の対策が必要.
+ サロゲートペアがあるので, `String.length`は役に立たない.

### サロゲートペア対策済の文字列の長さチェック
+ UTF-16の文字コードをコードポイントに変換して長さをチェックする
```
const someStr = "......"

// [1]
let good_length_1 = Array.from(someStr).length

// [2]
let good_length_2 = [...someStr].length
```

## コードポイントと文字列の変換
+ `String.codePointAt({str})`: 文字列→コードポイント
+ `String.fromCodePoint({codepoint})`: コードポイント→文字列

## プロパティ/メソッド

| プロパティ/メソッド | 内容 |
| :-- | :-- |
| str.toLowerCase() | 小文字に変換 |
| str.toUpperCase() | 大文字に変換 |
| str.charAt(n) | n番目の文字を取得 |
| str.slice(start, end) = str.subString(start, end) | 部分文字列の取得 |
| str.indexOf(searchValue, fromIndex) | fromIndex以降のsearchValueを検索してインデックスを取得 |
| str.lastIndexOf(searchValue, fromIndex) | 末尾開始 |
| str.includes(searchValue, fromIndex) | 開始位置以降でsearchValueが含まれているかチェック |
| str.startsWith(searchValue, fromIndex) | fromIndex(=0)以降でsearchValueの値がマッチするかチェック |
| str.endsWith(searchValue, length) | 末尾開始でsearchValueがあるかチェック |


