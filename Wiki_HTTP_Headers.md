# HTTPのヘッダー

## 参考
+

## ヘッダーの種類
| ヘッダー名 | Request/Response | 内容 |
| :-- | :-- | :-- |
| User-Agent | Req | クライアント側で使用するブラウザ等の情報. 統計情報を算出したり. |
| Server | Res | サーバ側の情報 |
| Date | Req/Res | 日時 |
| ETag | Req/Res | 内容を要約する情報 |
| Keep-Alive | Req | - |
| Age | Req/Res | - |
| Allow | Req/Res | - |
| Cache-Control | Req/Res | - |
| Retry-After | Req | 再リクエストまでの要請時間 |
| Location | Res | レスポンスの発信元リソースURL |
| If-Modified-Since | Req | - |
| If-Unmodified-Since | Req | - |
| Last-Modified | Req | - |
| Max-Forwards | Req/Res | - |
| Vary | Res | レスポンス生成に影響を及ぼした可能性のあるヘッダー名 |
| Transfer-Encoding | Req | 内容の転送に使用する形式(チャンク形式, 圧縮形式など) |
| Content-Language | Req/Res | ボディの言語 |
| Content-Encoding | Req/Res | ボディのエンコード方式 |
| Content-Type | Req/Res | ボディの構造形式. Mimeタイプ application/text, application/x-www-form-urlencoded, multipart/form-data, application/jsonなど |
| Content-Length | Req/Res | ボディのバイト数 |
| Accept | Req/Res | Webクライアントが受理可能なメディア(Content-Type) |
| Accept-Charset | Req/Res | 受理可能な文字セット |
| Accept-Encoding | Req/Res | 受理可能なエンコード方式 |
| Accept-Language | Req/Res | Webクライアントが受理可能な自然言語(e.g. ja-JP) |
| Accept-Range | Req/Res | 受理可能な範囲 |
| Www-Authentication | Req | 認証に関する基本情報(要求認証の種類, 領域名) |
| Authorization | Req/Res | 認可情報 |
| Connection | Req/Res | 接続状態に関する通知 |
| Expect | Req | 期待するステータスコード |
| Host | Req | リクエストの送信先ホスト名やポート番号 |
| X-Powerd-By | Res | - | 
| Range | Req | 取得する範囲 |
| Cookie | Req | クライアント側が所持しているクッキー |
| Set-Cookie | Res | サーバからクライアント側に付与するクッキー |
| Expires | Req/Res | 有効期限 |
| From | Req/Res | 送信元メールアドレス |
| Origin | Req | オリジンをまたぐときにクライアント側でクライアントのオリジンを自動付与される |
| Referrer | Req | リファラ(閲覧者が一つ前に参照していたホスト名) |
| Access-Control-Request-Method | Req | オリジンを跨ぐときに以降のリクエストで許可をもらいたいメソッド名を指定する |
| Access-Control-Allow-Methods | Res | オリジンを跨いだリクエストを受けるときにレスポンス側で許可するメソッドを指定する |
| Access-Control-Request-Headers | Req | オリジンを跨ぐときに以降のリクエストで許可をもらいたいヘッダー名を指定する |
| Access-Control-Allow-Headers | Res | オリジンを跨いだリクエストを受ける時にレスポンス側で許可するヘッダー名を指定する |
| Access-Control-Allow-Origin | Res | オリジンを跨いだリクエストを受ける時にレスポンス側で許可するオリジンを指定する |
| Access-Control-Max-Age | Res | Prelightリクエストのキャッシュの有効期限 |
| Access-Control-Expose-Headers | Res | オリジンを跨いだリクエストを受け取り,レスポンスを返すときにクライアント側にアクセスを許可するヘッダー名を指定する |
