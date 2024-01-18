# CORS(Cross Origin Resource Sharing)
+ オリジンを跨いだ通信時のセキュリティ機能

## 参考
+ 
+ 
+ 

### CORSリクエストの種類
+ XMLHTTPRequestやfetchAPIを用いる方法
+ 上記以外の方法(古いやり方)

#### XMLHTTPRequestやfetchAPIを用いない方法(古いやり方)
+ JSONP(JSPN with padding)プロトコル

##### JSONP
1. 事前にgetWeatherのようなデータを受け取るためのグローバル関数を定義する
2. <script>タグを生成してgetWeatherという関数名をCallbackクエリパラメータとして与える.
3. 

#### XMLHTTPRequestやfetchAPIを用いる方法
+ 単純なリクエスト
+ 単純でないリクエスト(Prelightリクエストでサーバ側のセキュリティを覗き見して以降、アクセスする方式)

