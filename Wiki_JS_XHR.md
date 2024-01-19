# JSのXHR(XMLHttpRequest)の使い方

## 参照
+
+


## クラス図
<img width="505" alt="XHRクラス継承" src="https://github.com/inoueshinichi/Wiki_Web/assets/13689269/bc76d686-3d4e-41f0-a231-9941291d2413">

## プロパティ
| プロパティ | 型 | 内容 |
| :-- | :-- | :-- |
| *.readState | number | 読み取り専用. リクエスト状態を示す数値. |
| *.response | ArrayBuffer or Blob or Document or JSON or string | 読み取り専用. *.responseTypeで判別. |
| *.responseText | string or null | 読み取り専用. レスポンスボディを文字列で取得する. 失敗or未送信時null |
| *.responseXML | Document or null | 読み取り専用. レスポンスボディをDocumentで取得する. 失敗or未送信時null. ※ WebWorkerで使えない. |
| *.status | number | HTTPレスポンスのステータスコード |
| *.statusText | string | HTTPレスポンスステータスコードに対応した文字列. |
| *.timeout | number | リクエストを自動的に閉じるまでのタイムアウト時間. 単位ミリ秒 |
| *.upload | - | XMLHttpRequestUploadでuploadプロセスを表す. |
| *.withCredentials | boolean | CORSのリクエスト時にクッキーや認証情報をヘッダーを介して渡すか否か |

## 標準外のプロパティ
| プロパティ | 型 | 内容 |
| :-- | :-- | :-- |
