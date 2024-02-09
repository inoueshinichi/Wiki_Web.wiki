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

## 中止による失敗の取り扱い
+ AbortSignalによって非同期処理が中止された場合, 結果は失敗.
+ DOMExceptionオブジェクトがスローされる
+ err.nameが`AbortError`となっている

```
// AbortControllerの定義
const controller = new AbortController();

// ウィンドウ全体に関するイベント
// loadイベント: *.htmlページが読み込み完了時に処理を発生するイベント
// DOMContentLoadedイベント: DOM要素の解析が完了したタイミングで発生するイベント
// scrollイベント: ウィンドウスクロール時に発生するイベント
// selectstartイベント: テキストが選択されたときに発生するイベント
// resizeイベント: ウィンドウのサイズが変更されらときに発生するイベント
// visibilitychangeイベント: ブラウザのタブの表示状態が変わったときに発生するイベント

// クリックに関するイベント
// clickイベント: クリックしたときに発生するイベント
// dbclickイベント: ダブルクリックしたときに発生するイベント

// マウスイベント
// mousedownイベント
// mouseupイベント
// mouseenterイベント
// mouseleaveイベント
// mouseoverイベント
// mouseoutイベント
// mousemoveイベント

// フォーム操作に関するイベント
// submitイベント: フォームを送信したときに発生するイベント
// resetイベント: フォームをリセットしたときに発生するイベント
// selectイベント: 入力フォームで入力した文字を選択したときに発生するイベント
// inputイベント: フォーム入力に値を入力したときに発生するイベント

// キーボード操作に関するイベント
// keypressイベント: キーを入力したときに発生するイベント
// keydownイベント: キーを押したときに発生するイベント
// keyupイベント: キーを入力してして離したタイミングで発生するイベント

// フォーカス操作に関するイベント
// focusイベント: フォーカス時に発生するイベント
// blurイベント: フォーカスから外れたときに発生するイベント
// changeイベント: オブジェクト値の変更後フォーカスを離したときに発生するイベント

// ドラッグ&ドロップに関するイベント
// dragstartイベント: ドラッグ開始時に発生するイベント
// dragendイベント: ドラッグ終了時に発生するイベント
// dragoverイベント: ドラッグオブジェクト上にある時に発生するイベント
// dragenterイベント: ドラッグ中にオブジェクトに入るときに発生するイベント
// dragleaveイベント: ドラッグ中にオブジェクトから外れるときに発生するイベント
// dragイベント: マウスがドラッグしている間に発生するイベント
// dropイベント: ドロップするときに発生するイベント

// タッチ操作に関するイベント
// touchstartイベント: オブジェクトにタッチしたときに発生するイベント
// touchmoveイベント: オブジェクトをタッチしているときに発生するイベント
// touchendイベント: オブジェクトのタッチが終わるときに発生するイベント

window.addEventListener("DOMContenLoaded", () => {
  try {
    console.log('DOMの解析終了');
  } catch (err => {
    if (signal.name ==== 'AbortError') {
      console.log(`DOMException: ${signal.name}`);
    }
  }
}, { signal: controller.signal });

// 非同期ルーチンに中断通知
controller.abort(); // Notify
```

## 中止に失敗を判断する方法
```
const controller = new AbortController();
fetch('url', { signal: controller.signal })
.then((res) => { console.log("成功", res); })
.catch((err) => {
  if (err instanceof DOMException && err.name === "AbortError") {
    console.log('中止 by AbortSignal');
  } else {
   console.log('その他の失敗', err); 
  }
});

// 非同期ルーチンに中断通知
controller.abort();
```

