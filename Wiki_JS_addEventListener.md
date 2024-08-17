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


## イベントを定義する
+ 要素.addEventListener(イベントの種類, 処理);
```
elem.addEventListener(type, listener [, opt]);
opt: capture, once, passive, falseで標準操作.
```

### コード全体をDOMContentLoadedイベントリスナーで括ることでHTMLの先頭に`<script>`タグを配置できる
```
document.addEventListener('DOMContentLoaded', () => {
  // イベントリスナー1

  // イベントリスナー2

}, false);
```

### イベントトリガーの種類

#### 読み込み
| イベント | 説明 |
| :-- | :-- |
| abort | 画像の読み込みを中断したとき |
| load | ページ/画像の読み込みが完了したとき |
| unload | ほかのページに移動するとき |

#### キーボード
| イベント | 説明 |
| :-- | :-- |
| keydown | キーボードが押された |
| keypress | キーボードが押し続けられている |
| keyup | キーボードが押された状態から放された |

#### マウス
| イベント | 説明 |
| :-- | :-- |
| click | クリック |
| dblclick | ダブルクリック |
| mousedown | マウスボタンをクリックした |
| mouseup | マウスボタンを放した |
| mouseenter | マウスカーソルが要素に触れた |
| mouseover | マウスカーソルが要素に触れた(子要素まで伝搬) |
| mouseleave | マウスカーソルが要素から離れた |
| mouseout | マウスカーソルが要素から離れた(子要素まで伝搬) |
| mousehover | マウスカーソルが要素に触れ続けている |
| mousemove | マウスカーソルが動いた |
| contextmenu | コンテキストメニューが表示される前 |
| wheel | マウスホイールを回しているとき |

#### フォーム
| イベント | 説明 | 対象要素 |
| :-- | :-- | :-- |
| input | 内容が変化したとき | input, select |
| change | 内容が変更し、フォーカスを離れた時 | input, select |
| reset | リセットボタンを押した時 | form |
| submit | サブミットボタンを押した時 | form |

#### フォーカス
| イベント | 説明 |
| :-- | :-- |
| blur | 要素からフォーカスが離れたとき(ハンブリングしない) |
| focus | 要素がフォーカスされた時(ハンブリングしない) |
| focusout | 要素からフォーカスが離れたとき(ハンブリング) |
| focusin | 要素がフォーカスされた時(ハンブリング) |

#### 編集
| イベント | 説明 |
| :-- | :-- |
| copy | コピー操作をしたとき |
| cut | 切り取り操作をしたとき |
| paste | 貼り付け操作をしたとき |

#### その他
| イベント | 説明 |
| :-- | :-- |
| resize | 要素のサイズを変更したとき |
| scroll | スクロールしたとき |

## タイマーによる定期実行とOneShot実行

### 定期的に処理を実行
+ `setInterval` 
+ `clearInterval`
+ タイマーID = \[window\.]setInterval(処理, 間隔(ms));
+ \[window\.]clearInterval(タイマーID);

### e.g. タイマーによる定期処理
```
var add = function(x) {
  var sum = x + 1;
  document.write(sum);
}

setInterval(function() { add(5); }, 100); // 666666...
setInterval("add(5)", 100); // 666666...
```

## 指定時刻後に1度だけ処理を実行する 
+ `setTimeout`
+ setTimeout(処理, 経過時間(ms));
