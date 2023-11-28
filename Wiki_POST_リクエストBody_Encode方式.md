# Wiki_POST_リクエストBody_Encode方式

## 参考
+ https://zenn.dev/bigen1925/books/introduction-to-web-application-with-python/viewer/post-parameters
+ https://nodejs.keicode.com/nodejs/express-params-multipart.php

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
+ `$ npm install multer` for multipart/form-data
```
const express = require('express');
const app = express();

app.use(express.json()); // application/json形式に対応する
app.use(express.urlencoded({ extended: true })); // application/x-www-form-urlencoded形式に対応する

// multipart/form-data形式に対応する
const multer = require('multer'); // `multipart/form-data` of HTTP <form>
const mediaImageDir = path.join(__dirname, "public", "media", "image"); // form内のMediaに該当する項目を保存するディレクトリを指定

//Set Storage Engine
const storage = multer.diskStorage({
    destination: mediaImageDir,
    filename: function (req, file, cb) {
        cb(null, file.fieldname + '-' + Date.now() +
            path.extname(file.originalname));
    }
});
const uploader = multer({ storage: storage });

// ファイルのアップロードを受け付ける
const imageItem = 'imageFile'; // multipart/form-data形式の<form>内のname属性が`imageFile`に該当する場合
app.post("your/path/to/upload/media, uploader.single('image'), async (req, res) => {
 // 取得した画像を扱う

});