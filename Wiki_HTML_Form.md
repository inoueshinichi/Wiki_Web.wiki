# HTML Form要素

## 基本形
```
// html
<form class="my_form" 
      name="unique_name"
      accept-charaset="utf-8"
      method="get"
      enctype="application/x-www-form-urlencoded" 
      target="_self"
      action="#"
      autocomplete="on">
  <label for="my_input" name="my_input_label">
    <input id="my_input" name="my_input" type="text"></input>
  </label
  
</form>
```

## Content-Type: application/x-www-form-urlencoded
+ URL文字列として利用可能な文字列のみを使って様々なデータを表現するフォーマット
+ URLの最後のクエリ`~?key1=val1&key2=val2...`の形式に変換する.
+ URLに使えない文字は, UTF-16 -> UTF-8 -> %XX(URLエンコーディング) -> クエリに設定
+ UTF-8でエンコードできないバイナリデータ(画像など)は, 送信時に暗黙的に切り捨てられるので注意.

## Content-Type: multipart/form-data; boundary=セパレータ
+ `<form enctype="multipart/form-data">`が必要
+ formの各項目が特殊なセパレータ文字列で分割される.
+ セパレータは,送信側が決めて良い.
+ フォームデータの中に絶対に出現しない文字(列)にする必要がある.
+ およそ, ブラウザがランダムな文字列を生成して差し込む.
+ フォームの項目毎にデータの性質を示す`Content-Disposition`や`Content-Type`の補助情報が付与される
+ 各項目毎にサーバに対してデータの解釈方法を伝えることができるところが利点.
+ この恩恵によりバイナリデータとテキストデータを一つのフォームクエリに混在させることができる.
+ 同じ項目名で複数のデータを送信したい場合, application/x-www-form-urlencodedと同じく, 別々の項目として送信する.

## formのオプション
+ accept-charset
+ action
+ autocomplete
+ enctype
+ method
+ name
+ novalidate
+ target
+ autocapitalize
+ rel

### name
+ form名前. フォーム内で一意かつ空文字であってはならない. 必ず指定する.

### target
+ formを送信した後に受け取ったレスポンスの表示先を示す.
+ 指定形式は, 閲覧コンテキスト(タブ, ウィンドウ, インラインフレーム等)の名前やキーワード.
+ 下記のformtarget属性で上書き可能

#### 特別なtargetキーワード
| キーワード | 意味 |
| :-- | :-- |
| _self | (デフォルト) 現在と同じ閲覧コンテキストに読み込む |
| _blank | 無名の新規閲覧コンテキストに読み込む(新規タブを創る?) |
| _parent | 現在の親閲覧コンテキストに読み込む. 親がない場合, _selfと同等. |
| _top | 最上位(root)の閲覧コンテキストに読み込む. |

#### formtarget属性を指定できるform内タグ
+ `<button>`
+ `<input type="submit">`
+ `<input type="image">`

### accept-charset
+ デフォルトはHTMLページと同じエンコーディング
+ "utf-8"一択

### action
+ フォーム送信後に受信して処理するプログラムのURL
+ URLが決まっていない/開発中は, `#`を指定すると<form>タグがあるページにリダイレクトされる(画面表示が変わらない)
+ 下記のformaction属性で上書き可能. method="dialog"が指定されている場合, 無視される.

#### formaction属性を指定できるform内タグ
+ `<button>`
+ `<input type="submit">`
+ `<input type="image">`

### encrypt
+ method属性が`POST`であるとき、リクエストの本体(payload)のエンコード方式を指定する.
+ MIMEタイプを指定する.
+ 近年はHTMLの`<form>`を用いず, JSを使用して`Content-Type: application/json utf-8;`形式でバイナリをBASE64文字列に変換してすべてテキストベースでやり取りするのが主流.
+ 下記のformenctype属性で上書き可能

#### リクエストの本体(payload)のエンコード方式
| MIMEタイプ | 説明 |
| :-- | :-- |
| application/x-www-form-encoded | リクエスト本体をURL文字列(URLで有効な文字列)にエンコードする. |
| multipart/form-data | `<form>`内の各タグに識別子を付けてエンコードする. `<form>`に`<input type="file">がある場合に使用する. 文字列とバイナリを混在できる. | text/plain | charset-typeの文字コードで表現された素のテキストデータ. デバッグ時に有効. |

#### formenctype属性を指定できるform内タグ
+ `<button>`
+ `<input type="submit">`
+ `<input type="image">`

### method
+ GET : formデータは, action属性で指定したURLの末尾にURLクエリ(?key1=value1&key2=value2...)として追加する.
+ POST : formデータは, リクエスト本体(payload)に指定エンコード方式で格納して送信される.
+ DIALOG : `<dialog>`要素の中に`<form>`要素がある場合に使用し, 送信操作を行うとダイアログが閉じてsubmitイベントを発行するが, 実際にformデータの送信はしない.
+ 下記のformmethod属性で上書き可能

#### formmethod属性を指定できるform内タグ
+ `<button>`
+ `<input type="submit">`
+ `<input type="image">`

### novalidate
+ この属性を定義すると, formデータの検証が行われない.
+ 下記のformnovalidation属性で上書き可能

#### formnovalidation属性を指定できるform内タグ
+ `<button>`
+ `<input type="submit">`
+ `<input type="image">`

### autocapitalize
+ iOSのSafari用. 
+ `none`,`sentences`,`words`,`charasets`から選択する.

### rel
+ 注釈やリンク種別を並べて指定する.
+ `rel = "{1} {2} {3} ... {N}"

#### 注釈
| 注釈 | 内容 |
| :-- | :-- |
| external | - |
| nofollow | - |
| opener | - |
| noopener | - |
| nopreferrer | - |

#### リンク種別
| リンク種別 | 内容 |
| :-- | :-- |
| help | - |
| prev | - |
| next | - |
| search | - |
| lisence | - |


## フォーム内タグ
+ `<input name="{NAME}" type="{TYPE}"></input>`
+ `<button></button>`
+ `<label for="{ID}"></label>`
+ `<textarea name="{NAME}"></textarea>`
+ `<select name="{NAME}"><option></option>...</select>`


### `<input>`要素
+ typeでデータ形式を指定する
+ `<input name="{NAME}" type="{TYPE}"></input>`
+ name : 一意な名前
+ required : 必須入力
+ multiple : 複数指定 (if type="file", type="image") 
+ disabled : 入力成否

#### `<input>`要素のtype属性
| type | 説明 |
| :-- | :-- |
| "text" | テキスト |
| "email" | メール |
| "tel" | 電話番号 |
| "password" | パスワード |
| "radio" | ラジオボタン |
| "image" | 画像ファイル形式 (image/png, image/jpg) |
| "file" | 任意のファイル形式 |
| "submit" | `<button>`と同じ | 

### `<textarea>`要素
+ `<textarea name="{NAME}"></textarea>"

+ required : 必須入力
+ cols : 列数
+ rows : 行数
+ disable : 入力成否
+ readonly : 読み取りのみ


### `<select>`要素
+ name : 一意な名前
+ autofocus : 
+ disabled : 
+ form : 
+ multiple : 
+ required : 
+ size : 


### `<option>`要素
+ label : 
+ selected : 
+ value : どの項目が選択されたのかを認識するためのもの. フォーム送信時に, select要素とoption要素のvalueの値がペアになってサーバ上のプログラムに送信される.


## cursor属性

| 属性 | 形状 |
| :-- | :-- |
| default | 矢印 |
| pointer | ミッキーの指 |
| crosshair | 十字線 |
| help | ? |
| wait | - |
| progress | - |




