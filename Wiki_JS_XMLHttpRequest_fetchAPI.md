# Ajax通信(非同期通信) : XMLHttpRequestとfetchAPIの使い方

## 参考
+ XMLHttpRequest
+ fetchAPI

## XMLHttpRequest
+
```
const xhr = new XMLHttpRequest();
xhr.open("GET", url, false/*第3引数をfalseにすることで同期処理にできる*/);

// HTTPリクエストヘッダの定義


// 成功時のコールバック
xhr.onload = () => { };

// 失敗時のコールバック
xhr.onerror = () => { };

// HTTPリクエストの送信
xhr.send();
```