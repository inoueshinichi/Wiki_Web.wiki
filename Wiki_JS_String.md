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
| str.trim() | 空白, \t, \v, \r, \n, \fを前後で削除 |
| str.trimStart() | 先頭トリム |
| str.trimEnd() | 末尾トリム |
| str.replace(subStr, repStr) | 最初に発見したsubStrをrepStrに置換 |
| str.replaceAll(subStr, repStr) | すべてのsubStrをrepStrに置換 |
| str.split(sep, limit) | 文字列の分割. sep: 区切り文字. limit: 分割回数の上限 |
| str.padStart(targetLength, paddingStr) | 先頭文字に指定の文字をパディング |
| str.padEnd(targetLength, paddingStr) | 末尾文字に指定の文字をパディング |
| str.repeat(count) | 文字列を指定回数だけ繰り返して連結 |

## 文字列の正規化
+ NFD: 正規分解
+ NFC: 正規合成
+ NFKD: 互換分解
+ NFKC: 互換合成
+ 基本的にNFKC: 互換合成を使う
+ `str.normalize(form: 正規化(NFD,NFC,NFKD,NFKC)`



