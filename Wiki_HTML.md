# HTMLの基本

## HTML要素

### 空要素
+ 終了タグが存在しないもの
+ 末尾に`<input type="email" name="mymail" />`のように`/`スラッシュを入れる書き方もある

#### 空要素の種類(主要)
| 空要素 | 用途 |
| :-- | :-- |
| \<area\> | イメージマップを作成するときに使用する. |
| \<base\> | WebサイトのベースとなるURLを指定する. \<head\>要素内で使用する. |
| \<br\> | 改行 |
| \<col\> | 表組みの際のセルの設定を行う. |
| \<embed\> | 埋め込みコンテンツを読み込む. |
| \<hr\> | 区切りを入れる. |
| \<img\> | 画像を挿入する. |
| \<input\> | フォームの入力コントロール. |
| \<link\> | スタイルシートなどの外部ファイルを読み込む. |
| \<meta\> | \<head\>要素内で定義などを記述する. |
| \<param\> | \<object\>要素内で設定などを記述する. |
| \<source\> | \<video\>要素内などで,リソースの場所を指定する. |
| \<track\> | \<video\>要素内などで,字幕などを設定する. |
| \<wbr\> | 改行が可能な位置を示す. |


### HTML要素の分類
| コンテンツ | 説明 |
| :-- | :-- |
| セクショニング・コンテンツ | `<section>`などセクション(領域)を分ける要素 |
| ヘディング・コンテンツ | `<h1>`から`<h6>`までの見出しの要素 |
| フレーシング・コンテンツ | `<p>`要素など, ページ内テキスト要素 |
| 埋め込み・コンテンツ | ビデオ埋め込みなど, 外部コンテンツを埋め込む要素 |
| インタラクティブ・コンテンツ | `<button>`要素など, ユーザー操作を受け付ける要素 |
| メタデータ・コンテンツ | `<style>`など, 主に`<head>`要素内に記述する要素 |
+ 各要素は重複している場合もある
```
 ---------------- {フロー・コンテンツ} ------------------
 |  |---------- {フレーシング・コンテンツ} -------------| |
 | {インタラクティブ・コンテンツ}                        | |
 |  | {埋め込み・コンテンツ}                           | |
{メタデータ・コンテンツ}                                | |
 |  |---------------------------------------------| |
 | {ヘディング・コンテンツ } {セクショニング・コンテンツ}        |
 ---------------------------------------------------
```

### セクショニング・コンテンツの一覧
| 要素 | 説明 |
| :-- | :-- |
| `<header>`要素 | サイトのヘッダーであることを示す |
| `<main>`要素 | サイトのメイン部分であることを示す |
| `<nav>`要素 | ナビゲーションであることを示す |
| `<footer>`要素 | フッターであることを示す |
| `<section>`要素 | 領域を示す |
| `<article>`要素 | 記事であることを示す |
| `<aside>`要素 | 補足的な内容であることを示す |


### レイアウトを調整ためにグループ化するタグ
| Name | Content |
| :-- | :-- |
| \<div\> | ブロック(改行あり). グローバル属性のid属性かclass属性をつけて, スタイルを見分ける印を付与する |
| \<span\> | インライン(改行なし). あとは, \<div\>と同じ容量で属性タグをつける. |
| \<section\> | 

#### id属性とclass属性の使い分け
+ id属性もclass属性も要素を見分ける印として使用する
+ 最も大きな違いは1ページで使用できる回数(id属性:1回/ページ, class属性:複数回/ページ)
+ 基本方針 CSS用:class属性, JavaScript用:id属性


### 段落 `<p>`
```
<p>段落</p>
```
+ paragraph
+ 前後の行に空白が生まれて文章が読みやすくなる
+ インライン要素(改行なし)

### 注意書き
+ `<span class="required">注意書きラベル名</span>`
```
<label for="mymail">メールアドレス <span class="required">必須</span></label>
<input id="mymail" type="email" name="mymail">
```

### リンクを設定する`<a>`
+ `<a href="リンク先" target="_self">...</a>`

#### リンクの開き方を調整する`target`
| tagetの値 | 説明 |
| :-- | :-- |
| _blank | 新しいウィンドウ・タブで開く |
| _self | 自分自身のウィンドウ・フレームで開く |
| _top | フレームを解除して開く |
| _parent | 親フレームで開く |
+ _topと_parentは`<flame>`要素という「フレーム」を作成するときのみに使用されるが, 現在`<flame>`自体が利用されていないため, 使用しなくてよい.


### 入力フォーム `<input>`
+ `<input type="入力タイプ" name="フォーム名" placeholder="プレースホルダー">`

```
<input type="email" name="mymail" placeholder="placeholder">
```
+ 空要素(閉じタグがない)

#### type属性
| タイプ | 説明 |
| :-- | :-- |
| text | 一般的なテキスト |
| password | パスワード(入力内容が隠れる) |
| email | メールアドレス |
| url | URL |
| file | ファイルパス(ローカルホスト上のファイルを指定できる) |
| tel | 電話番号 |
| number | 数値 |
| date | 日付 (datetime, datetime-local, month, time, week) |
| search | 検索キーワード |
| radio | ラジオボタン |
+ 各端末(PC/モバイル)によって入力時の画面挙動が変わるので注意.
+ 入力タイプに対応できないブラウザは`text`とみなされる.

#### name属性
+ フォームを送信したときに, サーバーサイドプログラムに渡される名前となる. 重複禁止.
+ 通常は, サーバーサイドプログラムによって仕様を決める.

#### 必須項目
+ required属性をつける
+ `<input type="text" id="name" name="name" required>`

#### 複数入力
+ multiple属性をつける
+ `<input type="file" id="input_file" name="file" multiple>`

#### フォームのデフォルト値
+ value属性で初期値を設定する
+ `<input type="text" name="sample" value="初期値">`

#### フォームのバリデーション
+ pattern属性でデータ形式を検証する
+ `pattern="^([a-zA-Z0-9]{0,})$"`

### ボタン `<button`>
+ 書式`<button type="ボタンタイプ">ラベル</button>`
+ リセットボタン `<button type="reset" value="リセット">`

#### type属性
| Name | Content |
| :-- | :-- |
| submit | 送信ボタン. フォームが送信される. |
| reset | リセットボタン. フォームに入力した内容をクリアする. |
| button | JavaScriptと組合せて使用する. |

### ドロップダウンリスト`<select>`と`<option>`

```
<select name="パーツ名">
  <option value="値">表示ラベル</option>
  ...
</select>
```

例<br>
```
<select id="self_id" name="self_name">
  <option value="" selected>選択してください</option>
  <option value="会社員">会社員</option>
  <option value="学生">学生</option>
  <option value="その他">その他</option>
</select>
```
+ `size属性`を追加するとリストボックスになって一覧を一括で見せることができる. しかし, 使わない.
+ `multiple属性`を追加すると複数選択可能になる
+ `selected属性`で初期の選択をする


### リストを作る `<ol>,<li>`
+ ol : Ordered List
+ li : List Item
```
<ol>
    <li>row1</li>
    <li>row2</li>
</ol>
```
+ `<ol start="開始数字" type="リスト行頭のタイプ" reversed>`

#### type属性
+ 1 : 数字(デフォルト)
+ a : 英小文字
+ A : 英大文字
+ i : 小文字のローマ数字
+ I : 大文字のローマ数字

#### reversed
+ 逆順に設定する

### 記述リスト
+ dl : Description List
+ dt : Description Title
+ dd : Description display
```
<dl>
  <dt>タイトル1</dt>
  <dd>記述1</dd>
  <dt>タイトル2</dt>
  <dd>記述2</dd>
</dt>
```

### チェックボックス
+ `<input type="checkbox" name="パーツ名" value="送信する値">`
```
<div class="checkbox">
  <label><input type="checkbox" name="q1" value="html">HTML</label>
  <label><input type="checkbox" name="q1" value="css">CSS</label>
  <label><input type="checkbox" name="q1" value="javascript">JavaScript</label>
</div>
```
+ 必ずラベル`<label></label>`で挟む


### ラジオボタン
+ `<input type="radio" name="パーツ名" value="送信値">`
```
<div>
  <label><input type="radio" name="q2" id="q2_1" value="1">理解できなかった</label>
  <label><input type="radio" name="q2" id="q2_2" value="2">だいたい理解できた</label>
  <label><input type="radio" name="q2" id="q2_3" value="3">理解できた</label>
  <label><input type="radio" name="q2" id="q2_4" value="" checked>回答しない</label>
</div>
```
+ `checked`属性で選択項目をフィルタリングする

#### ラジオボタン・チェックボックス
+ checked属性で初期値を設定
+ `<input type="checkbox" name="sample" value="" checked>`


### テキストエリア `<textarea>`
+ `<textarea name="パーツ名" cols="幅" rows="行数">初期値</textarea>`
```
<label for="message">ご意見</label>
<textarea name="message" id="message" rows="10"></textarea>
```

#### タグの内容がデフォルトになる
+ `<textarea name="sample">初期値</textarea>


### 画像を挿入 `<img>`
`<img src="画像ファイルの場所" alt="代替要素" width="画像の幅" height="画像の高さ">`

### 画像を中央に表示する
style.css  
```
img {
  display: block;
  margin: 0 auto;
}
```


## OGP(Open Graph Protocol)
SNSでWebページがシェアされた際に, 画像とタイトルを表示させるための指定.<br>
```
<meta property="og:local" content="ja_JP" />
<meta property="og:type" content="website" />
<meta property="og:title" content="H20 space - HTML初心者の勉強ページ" />
<meta property="og:description" content="技術者がWeb技術であるHTMLを学んでいます." />
<meta property="og:url" content="http://localhost:80/index" />
<meta property="og:site_name" content="H20 space" />
<meta property="og:image" content="http:/localhost:80/image/test_ogp.png" />
```

| Name | Contents |
| :-- | :-- |
| og:local | 言語. 日本語サイトなら「ja_JP」|
| og:type | Webページの種類. 「website」や「article」を指定. |
| og:title | ページタイトル. \<title\>要素と同じで構わない. |
| og:description | 説明. \<meta name="description"\>と同じで構わない. |
| og:url | ページのURL |
| og:site_name | サイト名 |
| og:image | サムネイル画像 |

## HTML,CSS,JavaScript,TypeScriptで使用する代表的なライブラリ
| ライブラリ名 | 適用先 | 説明 |
| :-- | :-- | :-- |
| BootStrap | CSS | デファクトスタンダードな修飾をする |
| jQuery | JavaScript | `$`によるAjax通信(非同期通信)を簡潔表記する. (オワコン気味) TypeScriptと相性が悪い. 処理が重い. |
| Vue.js | JavaScript | JavaScriptからUI表示を操作することに特化している. |
| React.js | JavaScript | - |




## 実体参照 規定にない特別な文字を表示する
+ &sss;
+ &#xxx;

| 文字実体参照 | 数値実体参照 | 表示 |
| :-- | :-- | :-- |
| `&quat;` | `&#38;` | `"` |
| `&amp;` | `&#39;` | `&` |
| `&apos;` | `&#39;` | `'` |
| `&lt` | `&#60;` | `<` |
| `&gt` | `&#62;` | `>` |
| `&copy;` | `&#169;` | `©` |
| `&reg;` | `&#174;` | `®` |
| - | `&#8451;` | `℃` |
| - | `&#8481;` | `Tel` |


## フォームを作成する `<form>`
+ フォームの内容を送信するためには, 親要素として`<form>`要素が必要.
+ `<form action="送信先" method="get" or "post">
+ action属性には, 入力したフォームの送信先を設定する. フォームの送信先は受信した内容を処理するプログラムが必要.

### method属性の値
#### get方式(デフォルト)
+ URLの一部に入力した内容を足して送信する方法. URLの末尾に`?`を付与して続けて送信内容を付け足す. 送信内容・・・URLパラメータ
+ URLを見れば内容が判明してしまうので, 個人情報の送信や大量のデータ送信には不向き.

Yahoo!JAPANで「HTML」を検索したときのURL  
```
https://search.yahoo.co.jp/search?p=html&search.x=1&fr=top_ga1_sa&tid=top_ga1_sa&ei=UTF-8&aq=0&oq=html&afs=
```

##### 変数の設定方法
+ `? ~ x={1}&y={2}&z={3}`

#### post方式
+ URLを変化させることなくフォームを送信する
+ 個人情報やパスワード, 大量のメッセージを送信する場合に使用する.


## URL先動画の埋め込み `<iframe>`
+ https://github.com/inoueshinichi/Wiki_Web/wiki/Wiki_iframe
+ ブラウザ内にクロスオリジンのコンテンツウィンドウを表示できる.
+ 通常, ブラウザはAPI経由のクロスオリジンアクセスを禁止しているが, `<iframe>`を用いるとバックドアとして利用できる.
+ セキュリティの観点から機能が禁止されていることもありえる.
+ ブラウザによって一部のプロパティが使えないので公式MWDを参照すること.
+ ブラウザ位のAPI経由(REST API)とはことなる通信プロトコル.
+ `<iframe>`による埋込みウィンドウへのJSスクリプトによるアクセスは, クロスオリジンだと禁止されている(Read Only).

### Youtube動画の埋め込み例
```
<iframe width="{width}" height="{height}" src="{Host}" title="{title}"
 frameborder="0" allow="accelemeter; autoplay; clipboard-write; encrypted-media; 
 gyroscope; picture-in-picture" allowfullscreen>
</iframe>
```


## 埋め込みJavaScript
+ `<script type="スクリプトのタイプ" language="スクリプト名"></script>`
+ typeとlanguageは省略可能
+ JavaScriptの場合(デフォルト) `<script type="text/javascript" language="javascript">`


## HTMLの決まり文句
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width">
  <meta name="description" content="Webページの説明">
  <meta name="keywords" content="会員,登録">
  
  <title>タイトル</title>
</head>
<body>

</body>
</html>
```
+ HTMLのバージョンを示す`<DOCTYPE>`
+ HTML文書であることを示す`<html>`
+ Webブラウザーに表示される内容を示す`<body>`
+ 表示されない内容を指定する`<head>`
+ 文字コードを設定する`<meta charset=[CHARSET]>`
+ ビューポートを設定する`<meta name="viewport" content="width=device-width initial-scale=1">`
+ Webページのタイトルを指定する`<title>`
+ Webページの説明を制定する`<meta name="description" content="[DESCRIPTION]">`
+ Webページに関するキーワード,タグを付与する`<meta name="keyword" content="[KEYWORD,TAG]">


## 現実的なHTMLテンプレート
```
<!DOCTYPE html>
<html lang="ja">
<head>
  <!-- 文字セット -->
  <meta charset="UTF-8">

  <!-- レイアウト -->
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

  <!-- Webページの説明 -->
  <title>タイトル</title>
  <meta name="description" content="Webページの説明">
  <meta name="keywords" content="キーワード">

  <!-- OGP設定 -->
  <meta property="og:local" content="ja_JP" />
  <meta property="og:type" content="ウェブサイト名" />
  <meta property="og:title" content="HTML初心者の勉強ページ" />
  <meta property="og:description" content="技術者がWeb技術であるHTMLを学んでいます." />
  <meta property="og:url" content="http://localhost:80/index.html" />
  <meta property="og:site_name" content="コンテンツ名" />
  <meta property="og:image" content="http:/localhost:80/static/images/ogp/ogp_img.png" />

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet"
      integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">

  <!-- jQuery JS -->
  <!--<script src="https://code.jquery.com/jquery-3.7.0.js"></script>-->

  <!-- Vue.js CDN -->
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

  <!-- React.js CDN -->
  
  <!-- PC Icon -->
    <link rel="shortcut icon" type="image/x-icon" href="static/icon/favicon-16x16.ico" sizes="16x16" />
    <link rel="shortcut icon" type="image/x-icon" href="static/icon/favicon-32x32.ico" sizes="32x32" />
    <link rel="shortcut icon" type="image/x-icon" href="static/icon/favicon-96x96.ico" sizes="96x96" />
    
    <!-- Android & iPhone Icon -->
    <link rel="apple-touch-icon" type="image/x-icon" sizes="57x57" href="/static/icon/nekosan_57x57.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="60x60" href="/static/icon/nekosan_60x60.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="72x72" href="/static/icon/nekosan_72x72.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="76x76" href="/static/icon/nekosan_76x76.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="114x114" href="static/icon/nekosan_114x114.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="120x120" href="static/icon/nekosan_120x120.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="144x144" href="static/icon/nekosan_144x144.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="152x152" href="static/icon/nekosan_152x152.ico" />
    <link rel="apple-touch-icon" type="image/x-icon" sizes="180x180" href="static/icon/nekosan_180x180.ico" />

</head>
  <body>

    <!-- Header -->
    <header class="header">
        <div class="header-inner">
            <a href="./index.html">
                <img src="your/path/to/site_logo.png" alt="LOGO">
            </a>
            <button class="toggle-menu-button"></button>
            <div class="header-site-menu">
                <nav class="site-menu">
                    <ul>
                        <li><a href="./concept.html">CONCEPT</a></li>
                        <li><a href="./menu.html">MENU</a></li>
                        <li><a href="./shop.html">SHOP</a></li>
                        <li><a href="./access.html">ACCESS</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Main -->
    <main class="main"></main>

    <!-- Footer -->
    <footer class="footer">
        <nav class="site-menu">
            <ul>
                <li><a href="./concept.html">CONCEPT</a></li>
                <li><a href="./menu.html">MENU</a></li>
                <li><a href="./shop.html">SHOP</a></li>
                <li><a href="./access.html">ACCESS</a></li>
            </ul>
        </nav>
        <a href="./index.html" class="footer-logo">
            <img src="./static/images/common/logo-footer.png" alt="">
        </a>
        <p class="footer-tel">TEL ***-****-****</p>
        <p class="footer-time">OPEN ***-*** **:**-**:**</p>
        <p class="copyright"><small>&copy;Shinichi Inoue</small></p>
    </footer>
    
    <!-- local JS -->
    <script src="your/path/to/**.js"></script>
  </body>
</html>
```


