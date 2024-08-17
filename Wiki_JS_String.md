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

