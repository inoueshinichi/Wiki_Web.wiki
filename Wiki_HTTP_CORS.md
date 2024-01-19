# CORS(Cross Origin Resource Sharing)
+ オリジンを跨いだ通信時のセキュリティ機能

## 参考
+ 
+ 
+ 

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
