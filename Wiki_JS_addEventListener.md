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

## HTMLタグの属性としてonXXXXを定義してイベントリスナーを登録する方法
+ 下記2つの方法がある
1. HTMLファイルに`onXXXX`メソッド名を記述して処理内容はJSに記述する方法.
2. HTMLファイルの`onXXXX`メソッドに直で処理内容を記述する方法.


### HTMLファイルとJSファイルを分ける場合
```
// HTML
<img id="cover" src="images/wings.mini.jpg"
  onmouseenter="imageEnter()"
  onmouseleave="imageLeave()" />

// JS
let pic = document.querySelector("#cover")

function imageEnter() {
  pic.src = "images/wings.jpg"
}

function imageLeave() {
  pic.src = "images/wings_mini.jpg"
}
```

### HTMLファイルにイベントリスナーを埋め込む場合
```
// HTML
<img id="#cover" src="images/wings.jpg"
  onmouseenter="document.querySelector("#cover").src="images/wings.jpg"
  onmouseleave="document.querySelector("#cover").src="images/wings_mini.jpg"
/>
```


## リンクをクリック時にイベントを実行する方法
+ アンカータグ`<a href></a>`のhref属性に`javascript:~`の形式でJSコードを直接埋め込む
```
// HTML
<a href="javascript:window.alert('Tiny-Tank!')">ダイアログを表示します</a>
```

