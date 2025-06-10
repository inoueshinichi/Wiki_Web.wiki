# JSONの基本仕様
+ Content-Type: `application/json; charset-utf-8`
+ 文字エンコード: `utf-8`, `utf-16`, `utf-32` のいずれか
+ 仕様上, UTF-8, UTF-16, UTF-32のいずれかでエンコードするため, 最初の4バイトを解析すれば自動でエンコーディングできる.
+ `charset=utf-8`で文字エンコードを直接指定可能
+ 明示的にJSONを表現したい場合は, UTLに`url/your/path/to/*.json`と名付けてリソース設計すべき


## 参考
+ Nodejs Express https://github.com/inoueshinichi/Wiki_Web/wiki/Wiki_POST_リクエストボディのエンコード方式
+ RapidJson https://rapidjson.org


## JSONで利用可能なデータ型
+ オブジェクト: `{ "property": { "first": "Tiny", "second": "Tank" } }`
+ 配列: `[ [10, 10], { "foo": "bar" } ]`
+ 文字列: どのような文字も`\uXXXX`でエスケープできる
+ 数値: 整数(10進数), 浮動小数点数
+ Boolean: true or false
+ null: null(必ず小文字)

### JSONで日時を指定する方法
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

### JSONでリンクを表現する方法
+ 絶対URIをそのまま文字列として格納する
```
{
  "href": "http://example.jos/foo/bar"
}
```

## JSONPによるクロスドメイン通信(CORS)
+ 旧型のCORS通信方法

### JSONP(JSON with Padding)
+ HTMLの`<script>`要素を用いると複数のサイトからなるJSスクリプトを読み込める
```
e.g.
# <link rel = "stylesheet" href="~"> も複数のサイトからスクリプトやCSSを呼べる

<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <script src="http://example.js/map.js"></script>
    <script src="http://excample.com/zip.js"></script>
  </head>
</html>
```
+ 上記は, ドメイン(example.jsとexample.com)からJSスクリプトファイルを読み込む
+ <script>要素は, 歴史的経緯によりブラウザの制限を受けない

## コールバックを活用するJSONP
+ オリジナルのJSONをクライアントが指定したコールバック関数名でラップして, ドメインの異なるサーバからデータを取得する
```
e.g. 図中のexample.jsにあるtext.html
<html xmlns="http://www.w3.org/1999/xmlns">
  <head>
    <title>クロスドメイン通信の例</title>
  </head>
  <body>
    <script type="text/javascript">function foo(zip) {
      alert[zip["zipcode")
    }</script>

    <script src="http://zip/readable/jp/1120002.json?callack=None"?>
    </script>
  </body>
</html>

// js
foo({
  "zipcode": 112002,
  "address: {
    "prefectue": "東京都",
    "city": "文京区",
    #city: "小い川
  }
})
```

## ExpressでJSONフォーマットのPOSTデータを扱う
+ `app.use(express.json())`が必要.
+ `req.body`が既にjson形式になっている.

```
const express = require('express');
const app = express();
app.use(express.json());

app.get('your/api', (req, res) => {
  const recievedJson = req.body;
  console.log(recievedJson);
});
```


## RapidJsonライブラリ
+ C++用のライブラリ

```
// something.cpp

std::ifstream file(name);
std::stringstream fileStream;
filestream << file.rdbuf(); // バイナリでファイル内全てを読み込む
std::string contents = fileStream.str();
rapidjson::StringStream jsonStr(contents.c_str());
rapidjson::Document doc;
doc.ParseStream(jsonStr);

// e.g
doc.IsObject();
int val = doc["version"].GetInt();
std::string str = doc["shader"].GetString();
const rapidjson::Value &texture = doc["texture"];
textures.IsArray();
textures.Size(); // rapidjson::SizeType (uint32)
doc["specularPower"].GetDougle();
const rapidjson::Value &indice = doc["indice"];
indice[0].GetUint(); // uint32

```