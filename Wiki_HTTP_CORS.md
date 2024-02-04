# CORS(Cross Origin Resource Sharing)
+ ブラウザには「基本的な操作は同一Originのみに限定する」仕組みがある -> Same-Origin-Policy
+ オリジンを跨いだ通信時のセキュリティ機能.

## 参考
+ 
+ 
+ 

## CORS通信ではクライアント側(ブラウザ)のリクエストに下記ヘッダを記載する
+ `Origin`: CORSの場合、自動でブラウザが付与してくれる.
+ `Access-Control-Request-Methods`: 許可して欲しいメソッドを確認する(サーバー側にお伺いを立てる)
+ `Access-Control-Request-Headers`: 許可して欲しいヘッダーを確認する(サーバー側にお伺いを立てる)

## CORS通信ではサーバー側のレスポンスヘッダーに下記ヘッダーを記載する
+ `Access-Control-Allow-Origin`: リクエストの許可するクライアントのオリジン
+ `Access-Control-Allow-Methods`: リクエストの許可するメソッド
+ `Access-Control-Allow-Headers`: リクエストの許可するヘッダー
+ `Access-Control-Expose-Headers`: クラアント側に読み取り許可するレスポンスヘッダー
+ `Access-Control-Max-Age`: Preflight Request(単純でないリクエストヘッダ)の送信をキャッシュする期間(秒)
+ `Access-Control-Allow-Credentials: true`: Cookie, Set-Cookie, WWW-Authentication, Authorization 等のヘッダーを許可する


## CORS関連の脅威
+ XSS(Cross-Site-Scripting)
+ CSRF(Cross-Site-Request Forgeries)

### XSS(Cross-Site-Scripting)
ユーザがWebサイトにアクセスすることで、不正スクリプトがClient(ブラウザ,スマフォ)側のV8エンジン上で実行されてしまうこと.<br>
※ 悪意のあるプログラムをローカル(PC)に注入されてしまう.
+ 被害例: Cookie内のセッション情報を抜き取られて、不正アクセスに利用される.

### CSRF(Cross-Site-Request Forgeries)
Webアプリ（サーバ制作者)のユーザーが意図しない処理をWebアプリ(サーバ)上で実行される.<br>
サーバに埋め込まれた悪意のあるスクリプト(地雷)を踏んで, クライアントが踏み台にされる.<br>
+ 被害例: ログインしたユーザしか実行できない記事の投稿処理を勝手にされる.

### XSSやCSRF等の脅威に対する対処方法
+ XHR: やることなし
+ fetchAPI: modeを'cors'に設定する.

## CORSリクエストの種類
+ XMLHTTPRequestやfetchAPIを用いる方法
+ 上記以外の方法(古いやり方)

### XMLHTTPRequestやfetchAPIを用いない方法(古いやり方)
+ JSONP(JSPN with padding)プロトコル

#### JSONP
1. 事前にgetWeatherのようなデータを受け取るためのグローバル関数を定義する
2. <script>タグを生成してgetWeatherという関数名をCallbackクエリパラメータとして与える.
3. サーバ側はデータをgetWeather(...)呼び出しにラップするようなレスポンスを動的に生成する.
4. クライアント側でスクリプトが実行されると, getWeather関数が実行されてデータを取得できる.
+ `<script src="~"></script>`は, 任意のクロスオリジンなリモートスクリプトを実行できる.

```
// クライアント側でコールバック関数を定義
function getWeather({ temperature, humidity }) {
  alert(`Temp: ${temperature}, Humid: ${humidity}`);
}

// コールバック関数をクロスオリジン経由で転送
let script = document.createElement('script');
script.src = "http://another.com/weather.json?callback=getWeather";
document.body.append(script);

// サーバから期待するレスポンス
getWeather({ temperature: 25, humidity: 76 });
```
+ クライアント側とサーバ側で合意のとれた通信なのでハッキングではない.

### XMLHTTPRequestやfetchAPIを用いる方法
+ 単純なリクエスト・・・特別な方法でなく, <form> or <script>で作成できるもの.
+ 単純でないリクエスト(Prelightリクエストでサーバ側のセキュリティを覗き見して以降、アクセスする方式)

#### 単純なリクエストの条件
+ Method: GET, POST, HEAD
+ Header: Accept, Accept-Language, Content-Language, Content-Type(text/plain, application/x-www-form-urlencoded, multipart/form-data)

単純なリクエストの挙動</br>
+ CORSに対する単純なリクエストの場合, クライアント側は必ずOriginヘッダを追加する. (Origin: リクエスト元オリジン)
+ サーバはリクエストのOriginヘッダを確認して, レスポンスヘッダにAccess-Control-Allow-Originを追加する.
+ クライアント(ブラウザ)は, サーバからのレスポンスヘッダ内にあるAccess-Control-Allow-Originを確認するとJSに処理を渡す.
+ CORSの場合, JSはデフォルト状態で単純なリクエストに対するレスポンスにしかアクセスできない.

#### 単純でないリクエスト
1. Prelightリクエストを送信してサーバ側のセキュリティ状況を確かめる
2. セキュリティ合意の下, 以降の通信を開始する

##### ブラウザがレスポンスにアクセスするときデフォルトで許可されているレスポンスヘッダ(単純でないレスポンス)
+ Cache-Control
+ Content-Language
+ Content-Type
+ Expires
+ Last-Modified
+ Params

サーバ側で定義した独自レスポンスヘッダへのアクセス権限をブラウザに対して許可するには,<br>
許可したいレスポンスヘッダをAccess-Control-Expose-Headersに明記する.<br>
※ Set-CookieとSet-Cookie2は, 設定しても意味がないので注意.<br>

##### 単純でないリクエスト・レスポンス(preflightリクエスト経由)
<img width="926" alt="CORS_preflightリクエスト" src="https://github.com/inoueshinichi/Wiki_Web/assets/13689269/1984cc88-3056-4e3a-bba8-39a770d4c96a">

#### Preflightリクエストの内容
+ クライアントランタイムがリクエストを投げる
+ OPTIONS {Path}
+ Host : {Server_Host}
+ Origin : {Client_Host}
+ Access-Control-Request-Method: {Method}
+ Access-Control-Request-Headers: {Header1, [Header2, ...]}

#### Preflightレスポンスの内容
+ サーバは200ステータスと下記ヘッダーを追加する必要がある
+ Access-Control-Allow-Methods: {Method1, [Method2, ...]}
+ Access-Control-Allow-Headers: {Header1, [Header2, ...]}
+ Access-Control-Max-Age: {Number}
+ fetchAPIまたはXHR側で`no-store`を指定すると必ずPreflightリクエストが発生する.
+ Preflight後続のCORSレスポンスでAccess-Control-Allow-Originを追加しないとPreflightが解法されないので注意.

### CORSのクレデンシャルヘッダーの送受信
+ デフォルトではクレデンシャル(CookieやHTTP認証)を送信しない.
+ 通常, {Origin}へのリクエストは, そのドメインすべてのクレデンシャルを伴うべき.
+ ただし, JSで生成されたCORSリクエストだけは例外.
+ クレデンシャルを追加するには, 設定が必要
+ サーバ側は, `Access-Control-Allow-Credentials: true`を追加する
```
// fetchAPI
fetch("http://another.com", {
  credentials: "include"
}); // http://another.comからのクレデンシャルを受信する設定

// XHR
const xhr = new XMLHttpRequest();
xhr.open("http://another.com", /*非同期*/true);
xhr.setHeader("Key", "Value");
xhr.onload = () => { // callback };
xhr.onerror = () => { // callback };
xhr.withCredentials = true; // // http://another.comからのクレデンシャルを受信する設定
xhr.send();
```

## Node.js/ExpressのCORS設定
+ corsライブラリ
+ `$ npm install cors`

```
// 共通
const express = require('express');
const cors = require('cors');
const app = express();

// すべてのパスに対してCORSを許可する設定
app.use(cors());

// 指定パス(API)&メソッドに対してCORSを許可する設定
app.get('{URL}', cors(), (req, res) => { // statement });

// 設定付きCORSの設定
const corsOptions = {
  origin: boolean, // trueでリクエストヘッダを登録. レスポンスヘッダにAccess-Control-Allow-Originを追加する
  origin: string, // 特定のオリジン
  origin: RegExp, // 正規表現で該当するオリジン
  origin: Array<string | RegExp>, // 複数オリジン
  methods: ["POST", "PUT", "DELETE"], // Access-Control-Allow-Methods
  methods: "POST,PUT,DELETE",
  allowedHeaders: ["Content-Type", "Authorization", "Content-Length"], // Access-Control-Allow-Headers,
  allowedHeaders: "Content-Type,Authorization,Content-Length",
  exposedHeaders: ["Content-Type", "Content-Length", "Content-Range"], // Access-Control-Expose-Headers,
  exposedHeaders: "Content-Type,Content-Length,Content-Range",
  credentials: boolean, // Access-Controll-Allow-Credentials: true [or None]
  maxAge: number, // Access-Control-Max-Age: 整数(ms) [or None]
  preflightContinue: boolean, // 次のミドルウェアにpreflightリクエストを渡すか否か. ※ この設定をtrueにしないと, API実装側でpreflightリクエスト[OPTIONS]を確認できない.
  optionSuccessStatus: number, // Preflightレスポンス(成功)時のステータスコード. 基本204にする.
};
app.get('{URL}', cors(corsOptions), (req, res) => { // statement });


// 動的にオリジンに対するCORS設定を行う
const corsOptions = {
  origin: function(origins, callback) {
    // statement
    return callback(err, origins);
  },
  ...
};
app.get("GET", cors(corsOptions), (req, res) => { // statement });


// Preflightリクエストのを{URL}のDELETEメソッドに対して受け入れを有効にする.
app.options("{URL}", cors());
app.del("{URL}", cors(), (req, res) => { // statement });

// すべてのURLに対してPreflightリクエストを有効にする
app.options("*", cors());

~~
// app.put("{URL}", cors(), (req, res) => { // statement });
// app.patch("{URL}", cors(), (req, res) => { // statement });
~
```
