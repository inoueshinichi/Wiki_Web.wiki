# JSのBlobオブジェクトの基本

## 参考
+ 
+ 

## Blob
+ 不変の生データであるファイルのようなものを扱う.
+ 構造化したバイナリデータ
+ Blobオブジェクトは, Fileオブジェクトの基底クラス

### JSのBlob
```
const blob = new Blob(array), Blob(array, options);

// ArrayBuffer, TypedArray, DataView, Blob, UTF-8文字列 を格納できる.
options = {
  type: MIMEタイプ
  endings: データがテキストの場合の改行文字列の解釈方法を指定する
};

// e.g.
const array = ['<p id="outer"><span id="inner">Hey, Taka!</span></p>'];
const blob = new Blob(array, { type: "text/html" });

```