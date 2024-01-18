# HTTPリクエストのプロパティ(JS)

## 参考
+ MDN公式 https://developer.mozilla.org/ja/docs/Web/API/Request

## Request
```
const req = new Request();
```

### Requestのプロパティ
| プロパティ | 型 | 内容 |
| :-- | :-- | :-- |
| *.body | ReadableStream | リクエストのボディ |
| *.bodyUsed | boolean | 使用中のリクエストか否か |
| *.cache | string | default, reload, no-cacheなど |
| *.credentials | string | omit, same-origin, includeなど |
| *.destination | string | リクエストの宛先(HostName/IP) |
| *.headers | Headers | リクエストヘッダ |
| *.integrity | string | サブリソースのハッシュ値(完全性)を保証するときに使う. e.g. sha256... |
| *.method | string | GET,POST,PUT,DELETE,OPTIONS,HEADなど |
| *.mode | string | cors, no-cors, same-origin, navigateなど |
| *.priority | string | リクエスト優先度. high,low,autoなど |
| *.redirect | string | リダイレクトのパーミッション. follow, error, manual |
| *.referrer | string | リクエストのリファラ. clientなど |
| *.referrerPolicy | string | no-referrerなど |
| *.url | string | リクエスト先URL |

### Requestのメソッド
| メソッド | 戻り値の型 | 内容 |
| :-- | :-- | :-- |
| *.text() | Promise<string> | 文字列 |
| *.arrayBuffer() | Promise<ArrayBuffer> | バイナリ配列 |
| *.blob() | Promise<Blob> | Web用に構造化されたバイナリデータ |
| *.clone() | Request | リクエストを複製 |
| *.formData() | Promise<FormData> | application/x-www-form-dataまたはmultipart/form-dataによるNameとURL文字列による構造化されたフォームデータ |
| *.json() | Promise<JSON> | application/json. JSON形式の文字列データ |


## Response
```
const res = new Response();
```

### Responseのプロパティ
| プロパティ | 型 | 内容 |
| :-- | :-- | :-- |
| *.body | ReadableStream | レスポンスのボディ |
| *.bodyUsed | boolean | 使用中のレスポンスか否か |
| 

 