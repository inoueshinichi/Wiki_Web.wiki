# BootStrapの基本
+ 人間中心設計による使用しやすいデザインを固めたCSSライブラリ

## 参考
+ Bootstrap https://getbootstrap.jp/docs/5.0/getting-started/introduction/

## Bootstrap
+ Twitter社が開発したCSSフレームワーク(デファクトスタンダード)
+ 自作CSSよりも先に読み込ませること
+ CDN(Contents Delivery Network) 専用の配信サーバを用意することで, CSSやJavaScriptなどをダウンロードさせることなく利用できる仕組み.

### 画面を中央に集める `Containers`
+ 幅を狭めて中央に寄せる効果がある.
+ http://getbootstrap.com/css/#overview-container
```
<div class="container">
  <header>
    <h1>ご利用アンケート</h1>
  </header>
</div>
```

### グリッドシステム
+ 画面を12個のColumn(列要素)に分割して, 利用したい幅の割合に応じてColumnを分け合う.
```
<div class="row">
  <div class="col-XX-X">
    ...
  </div>
  <div class="col-XX-X">
    ...
  </div>
</div>
```

#### 均等な分割幅
+ class="col-sm-6" : 12/6=2分割
+ class="col-sm-4" : 12/4=3分割

#### 不均等な分割幅
+ class="col-md-8" : 左側8列を使用
+ class="col-md-4" : 右側4列を使用

#### オフセットした分割幅 `col-XX-offset-X`
+ class="col-md-8 col-md-offset-2" : 左から2列の余白(オフセット), 中央に8列分の幅, 右は余り(12-2-8=2列)

### Bootstrapのブレイクポイント
+ ブレイクポイント: RWDでレイアウトが変わるポイントとなる画面幅

| 記号 | 画面幅 |
| :-- | :-- |
| xs | 768px未満 (~ 767px) |
| sm | 992px未満 (768 ~ 991px) |
| md | 1200px未満 (992 ~ 1199px) |
| lg | 1200px以上 (1200px ~) |
+ `col-sm-6`は, 画面幅が768pxまでは6列にする指定で, 768px未満になった場合, 12列に戻る

#### 複数のブレイクポイントを与える
```
<header>
<div class="row">
  <div class="col-md-8 col-sm-4 col-xs-6">
    <h1>ご利用アンケート</h1>
  </div>
  <div class="col-md-4 col-sm-8 col-xs-6 align-right">
    <a href="/">HOMEへ戻る</a>
  </div>
</div>
</header>
```
+ mdまでは8:4の分割
+ smまでは4:8の分割
+ xsまでは6:6の分割

## Bootstrapによるフォームスタイルの調整
+ class="form-group"
+ class="form-control"

```
<dev class="form-group">
  <label for="name">お名前</label>
  <input type="text" id="name" name="name" class="form-control">
</dev>
```

## ボタンスタイル
![ボタンスタイル](https://github.com/inoueshinichi/Book_HtmlCssJavascript/blob/main/resources/images/bootstrap_button_style.png)

スタイル<br>
| クラス | 表示 |
| :-- | :-- |
| btn-default | 白 |
| btn-primary | 青 |
| btn-success | 緑 |
| btn-info | 水色 |
| btn-warning | オレンジ |
| btn-danger | 赤 |
| btn-link | テキストリンクの見た目 |

サイズ<br>
| クラス | 表示 |
| :-- | :-- |
| btn-lg | 大きいボタン |
| btn-sm | 小さいボタン |



