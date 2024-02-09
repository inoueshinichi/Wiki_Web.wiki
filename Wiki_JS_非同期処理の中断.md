# 非同期処理の中断
+ 「中断」の概念 -> AbortSignalを非同期処理のスコープに注入する

## 参考
+ 
+ 

## AbortSignal
+ DOM仕様の一部. しかし, Node.js, Deno, CloudflareWorkersといったJSエンジン(V8)実行環境でも利用できる.
+ 非同期処理(関数)の引数オプションとして注入して, AbortSignalを通じて非同期ルーチンを中断させる.
+ 様々なBrowserAPI(WebAPI)がAbortSignalに対応している.

## AbortController
+ AbortSignalオブジェクトをプロパティに持つ管理オブジェクト
+ *.signalでAbortSignalを参照できる

### 独自定義の非同期処理への注入
```
// AbortControllerの定義
const controller = new AbortController();

// 非同期処理にAbortSignalを注入
(async function({signal: controller.signal}) {
  // 非同期ルーチン
  ...
  if (signal) {
    return;
  }
})();

// 非同期ルーチンに中断通知
controller.abort(); // Notify
```

### fetchAPIへの注入
```
// AbortControllerの定義
const controller = new AbortController();

fetch("https://example.com", { signal: controller.signal })
.then((data) => {
   ...
})
.catch(err => {
  ...
})
.finally(() => {
  ...
});

// 非同期ルーチンに中断通知
controller.abort(); // Notify
```

### addEventListenerへの注入
```
// AbortControllerの定義
const controller = new AbortController();

window.addEventListener("resize", () => {
  console.log("resize");
}, { signal: controller.signal });

// 非同期ルーチンに中断通知
controller.abort(); // Notify
```

