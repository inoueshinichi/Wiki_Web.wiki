# JavaScriptの基本

## 参照方式
+ 埋め込み型 : htmlの中で`<script></script>`で埋め込む
+ 外部参照型 : htmlの`<head></head>`要素の中で`<script src="your/path/to/**.js"></script>`

### JavaScriptの要素

#### document
+ JavaScriptが埋め込まれているhtmlファイル文書を示す
```
<script>
  // 文字列
  document.write("Hello world!");
</script>
```

#### Data
```
new Date(); // 今現在
new Date(年,月,日,時,分,秒); // 任意
new Date(日付文字列); // `December 17, 1995 03:24:00`など
```

## 要素のclass属性を変更する
```
var timer_id;
document.getElementById('start_stop').addEventListener('click', function() {

  if (this.innerHTML == 'START') {
    start = new Date();
    
    // タイマー開始
    timer_id = setInterval(goTimer, 10);
    
    // STOPボタンにする
    this.innerHTML = 'STOP'; // html要素を書き換える
    this.classList.remove('btn-primary'); // class属性を消す
    this.classList.add('btn-danger'); // class属性を追加
  } else {
    // STARTボタンにする
    this.innerHTML = 'START';
    this.classList.remove('btn-danger');
    this.classList.add('btn-primary');

    // タイマーを止める
    clearInterval(timer_id);
 }
}
```

## DOM操作
+ DOM (Document Object Model)
+ HTML要素をプログラムの対象(オブジェクト)として扱うためのAPI

### HTML要素オブジェクトの取得方法

| メソッド | 説明 | 型 |
| :-- | :-- | :-- |
| getElementById | id属性を使ってオブジェクトを取得する(idは一意) 主要 | Element |
| getElementsByClassName | class属性を使ってオブジェクトを取得する. class属性は複数あるので, オブジェクトのリストを取得する | HTMLCollection |
| getElementsByName | name属性を使ってオブジェクトを取得する. getElementsByClassと同じ使用方法. フォームで使用することが多い. | NodeList |
| getElementsByTagName | タグ名を使って取得する | HTMLCollection |
| querySelector | セレクターを使って取得する | Element |
| querySelectorAll | セレクターを使って取得する(複数) | NodeList |

#### document.getElementById
+ id属性でオブジェクトを取得できる
```
<script>
  document.getElementById('timer').innerHTML = '00:01:00';
</script>
``` 
+ document.write()以外を使用する場合, `<head></head>`内部,`<body></body>`の最後,または`<script></script>`に記述する

#### Array.prototype.forEach.callでループを回す
+ HTMLCollectionとNodeListは`forEach`を持っていないので, 下記でループを回す
```
const elements = document.getElementsByTagName('div')
Array.prototype.forEach.call(elements, element => {
  console.log(element)
})
```

### 要素の作成・追加・削除
| メソッド | 説明 |
| :-- | :-- |
| document.createElement(name) | 指定タグで要素を作成 |
| node.insertBefore(newElement, referenceElement) | referenceElementの前にnewElementを追加 |
| node.appendChild(newElement) | 最後の子要素として追加 |
| node.removeChild(child) | 子要素を削除 |

#### 新しい要素を作る `createElement`
```
var img;
img = document.createElement('img');
img.setAttribute('src', images[0].path); // 属性をつける
document.getElementById('img_unit').appendChild(img); // 子要素として追加
```

### あるノードを基点に別ノードを取得する方法
| プロパティ | 説明 | 型 |
| :-- | :-- | :-- |
| element.parentNode | 親要素 | Element |
| element.firstElementChild | 最初の子要素 | Element |
| element.lastElementChild | 最後の子要素 | Element |
| element.children | すべての子要素 | NodeList |
| element.previousElementSibling | 一つ前の要素 | Element |
| element.nextElementSibling | 一つ後の要素 | Element |


### 属性操作
| メソッド | 説明 |
| :-- | :-- |
| element.getAttribute(name) | 指定属性を取得 |
| element.setAttribute(name, value) | 指定属性を設定 |
| element.removeAttribute(name) | 指定属性を削除 |


## イベントを定義する `addEventListner`
+ 要素.addEventListener(イベントの種類, 処理);

イベント(主要)<br>
| イベント | 説明 |
| :-- | :-- |
| keydown | キーボードが押された |
| keypress | キーボードが押し続けられている |
| keyup | キーボードが押された状態から放された |
| mouseenter | マウスカーソルが要素に触れた |
| mousehover | マウスカーソルが要素に触れ続けている |
| mousemove | マウスカーソルが動いた |
| mousedown | マウスボタンをクリックした |
| mouseup | マウスボタンを放した |
| click | クリック |
| dblclick | ダブルクリック |
| change | 変更発生した |

## 定期的に処理を実行する `setInterval` `clearInterval`
+ タイマーID = \[window\.]setInterval(処理, 間隔(ms));
+ \[window\.]clearInterval(タイマーID);
```
var add = function(x) {
  var sum = x + 1;
  document.write(sum);
}

setInterval(function() { add(5); }, 100); // 666666...
setInterval("add(5)", 100); // 666666...
```

## 指定時刻後に1度だけ処理を実行する `setTimeout`
+ setTimeout(処理, 経過時間(ms));

## 配列操作
+ `var 配列名 = [値1, 値2, 値3, 値4];`
```
var pref = ['北海道', '青森', '岩手'];
pref.push('宮城'); // 末尾に追加
pref.pop(); // 末尾から取り出して削除
pref.shift(); // 先頭を削除
pref.unshift('北海道'); // 先頭に追加
pref.splice(1,2); // インデックス1から2個を削除 ('青森','岩手')
var len = pref.length(); 
var index = pref.indexOf('北海道');
var prefCopy = pref.slice(); // 配列のコピー
```

## ファイルを読み込む XMLHttpRequest
+ XMLと付いているが, XML以外の様々なデータファイルを扱える.
```
var ajax = new XMLHttpRequest();
ajax.open('GET', "your/path/to/images.json");
ajax.responseType = 'json';
ajax.send(null);
```

### 受け取るデータを指定 responseType
| プロパティ値 | データ型 |
| :-- | :-- |
| text | DOMString |
| arraybuffer | arraybuffer |
| blob | blob |
| document | Document |
| json | JSON |

### データを受信する `onreadystatechange`イベント
+ 非同期通信なので受信時用のハンドラを設定する
+ XMLHttpRequestオブジェクトが通信している間に, 状況が変化したときに何度も呼び出されるイベント
+ readyStateプロパティから状況を確認する
```
ajax.onreadystatechange = function() {
  if (ajax.readyState == XMLHttpRequest.DONE && ajax.status == 200) {
    for (var i=0; i<this.response.length; i++) {
      var data = this.response[i];

      var img = document.createElement('img');
      img.setAttribute('src', data.path);
      img.setAttribute('width', data.width);
      img.setAttribute('height', data.height);
      
      var caption = document.createElement('div');
      caption.className = 'inner';
      caption.innerHTML = '<p>' + data.memo + '<span>' + data.date + '</span></p>';

      var div = document.createElement('div');
      div.className = 'photo';
      div.appendChild(img);
      div.appendChild(caption);

      document.getElementById('img_unit').appendChild(div);
    }
   }
  };
```

#### readyStateプロパティ
| readyStateプロパティ | 定数 | 意味 |
| :-- | :-- | :-- |
| 0 | UNSENT | インスタンスができたが, openメソッドはまだ利用されていない |
| 1 | OPENED | openメソッドを利用した |
| 2 | HEADERS_RECIEVED | sendメソッドが利用され, HTTPのヘッダー部分が受信できた |
| 3 | LOADING | データを受信中である |
| 4 | DONE | 通信が終了して, すべてのデータが受信できた |

#### 受信内容を示す`response`プロパティ
+ 受信した内容は, XMLHttpRequestオブジェクトの`response`プロパティで参照できる

##### HTTPステータス(簡易)
| HTTPステータス | 意味 |
| :-- | :-- |
| 200 | 正常終了 |
| 301 | Webページが移動した(リダイレクト) |
| 401 | 認証が必要(クライアント側) |
| 404 | ファイルが見つからなかった |
| 500 | サーバー内部エラー |


## Promiseと`async/await`,`then/catch`による非同期通信の同期化

