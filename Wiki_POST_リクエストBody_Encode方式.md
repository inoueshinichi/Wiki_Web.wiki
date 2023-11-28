# Wiki_POST_リクエストBody_Encode方式

## 参考
+ https://zenn.dev/bigen1925/books/introduction-to-web-application-with-python/viewer/post-parameters

## 要約
+ HTTPのPOST時のBodyのエンコード方式は複数ある
+ 近年は,テキストベースの`application/json`を用いる.
+ HTMLとブラウザのみの組み合わせででは`application/json`を使用することはできない.
+ `application/json`は, 文字列なのでバイナリデータはBase64でエンコード/デコードして使用する.
+ `application/x-www-form-urlencoded`は, `<form>`の`enctype`属性を指定しない場合のデフォルト.
+ `application/x-www-form-urlencoded`は, URLで使用できる文字列に変換する.
+ `application/x-www-form-urlencoded`のエンコード方式は複雑. (URLで使用できない文字列->UTF-8エンコード->バイナリ毎に%XXとする)
+ `multipart/form-data`は, フォームの各項目毎に補助情報を付与することで, バイナリデータとテキストデータを混在して送信できる.
+ `multipart/form-data`は, `<form enctype='multipart/form-data'>`で使用可能になる.

## Node.jsのExpressでの対応
```
const express = require('express');
const app = express();

app.use(express.json()); // application/json形式に対応する
app.use(express.urlencoded({ extended: true })); // 
