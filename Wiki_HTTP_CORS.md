# CORS(Cross Origin Resource Sharing)
+ オリジンを跨いだ通信時のセキュリティ機能

## 参考
+ 
+ 
+ 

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
https://private-user-images.githubusercontent.com/13689269/297957260-544ac676-040c-4041-830c-59bf97b86cc3.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDU2NDAzNTQsIm5iZiI6MTcwNTY0MDA1NCwicGF0aCI6Ii8xMzY4OTI2OS8yOTc5NTcyNjAtNTQ0YWM2NzYtMDQwYy00MDQxLTgzMGMtNTliZjk3Yjg2Y2MzLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTE5VDA0NTQxNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTUwMTA1Yzk5YmU1NDk0ZWQxOTBiNDBjMGQ4MjM2OWMxMWZjZWUwNGFmN2RlYTJiMDllNWE3YWY1ZDRiM2MxNTEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ioW3dwSn5NhOFIkw_Ew8n2aYnRZpfQao_ObKKNpd_N4
