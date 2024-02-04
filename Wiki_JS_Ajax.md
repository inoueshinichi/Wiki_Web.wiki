# Ajax(Asynchronous JavaScript And XML)通信: XMLHttpRequestとfetchAPIの使い方

## URL
+ https://qiita.com/hisamura333/items/e3ea6ae549eb09b7efb9
+ https://www.webdesignleaves.com/pr/jquery/js-XMLHttpRequest.html
+ https://developer.mozilla.org/ja/docs/Web/API/XMLHttpRequest/load_event
+ https://qiita.com/ShinyaKato/items/64b6726c361f5377b0f3
+ https://developer.mozilla.org/ja/docs/Web/API/XMLHttpRequest_API/Synchronous_and_Asynchronous_Requests

## 概要
+ 非同期通信 (旧: XMLHttpRequest, 新: fetch API)
+ XMLHttpRequestオブジェクトで通信できる(パラメータにより同期通信も可能)
+ ファイルデータのデファクトスタンダードは, XMLからJSONに変わった.

## XMLHttpRequest
クライアントとサーバーの間でデータを伝送するための機能をクライアント側で提供する API です。<br>
ページ全体を再読み込みすることなく、URLからデータを読み出す簡単な方法を提供します。<br>
このAPIによって、ユーザの作業を中断させることなくWebページの一部を更新することができます。<br>

### Ajax通信に使用要素
+ XMLHttpRequest
+ JavaScript
+ DOM
+ XML(JSON, text, arraybuffer, blob, document)

#### ファイルを読み込む XMLHttpRequest
+ XMLと付いているが, XML以外の様々なデータファイルを扱える.
```
var ajax = new XMLHttpRequest();
ajax.open('GET', "your/path/to/images.json");
ajax.responseType = 'json';
ajax.send(null);
```

##### 受け取るデータを指定 responseType
| プロパティ値 | データ型 |
| :-- | :-- |
| text | DOMString |
| arraybuffer | arraybuffer |
| blob | blob |
| document | Document |
| json | JSON |

#### データを受信する `onreadystatechange`イベント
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

### fetch API
