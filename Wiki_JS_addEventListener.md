# JSのaddEventListner()メソッド

## 参考
+ 
+ 

## addEventListener
`element.addEventListener(type, listener[, options])`
+ options: falseで標準動作. もしくは, `{ k: v }`形式で特定の値を入力

### options
+ capture: captureフェーズでリスナーを実行. (options: trueと同義)
+ once: 初回イベントのみでリスナーを実行.
+ passive: passiveフェーズでリスナーを実行.

## 例
```
// HTML
<img id="cover" src="images/wings_mini.jpg"/>

// JS
let pic = document.querySelector("#cover")
pic.addEventListener("mouseenter", () => {
  this.src = "images/wings.jpg"
}, false)
```

## DOMContentLoadedイベントリスナー
+ JSが読み込まれた直後に発生するイベントリスナー
+ 昔ながらの方法. 現在はdeferを使う.
+ <script src="..." defer>と同じ
```
// 1 (JS)
document.addEventListner("DOMContentLoaded", () => {
  ...
  ...
}, false);

// 2 (HTML)
<script defer src="http://~/event_basic.js"></script>
```