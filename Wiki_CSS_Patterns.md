# CSSでよく使うパターン集

## 参考
+
+ 


## 新規タブで外部リンクを開く
+ <a href="{URL}" target="_blank"></a>

## <a>要素全体をリンクエリアにする
```
// html
<a href="{URL}">
  <img src="{your/path/to/img} alt="" />
  <div>Image Caption</div>
</a>

// css
a {
  display: block;
}
```

## マウスを置いたときに拡大表示する
```
// html
<div class="target">Mouse Hover Target</div>

// css
.target:hover {
  transform: scale(1.05);
  translation-duration: 0.2s;
}
```

## サイドバーの縮小率と余白を固定する
```
// html
<aside class="site_menu">
 <ul>
  <li>その１</li>
  <li>その２</li>
  <li>その３</li>
 </ul>
</aside>

// css
.site_menu {
  flex-shrink: 0; // ブラウザの幅が狭くなっても大きさを保つ
```

## スクロールしてもサイドバーを画面内に留める
```
// html
<aside class="site_menu">
  <div class="site_menu_inner">
    <ul>
      <li>その１</li>
      <li>その２</li>
      <li>その３</li>
    </ul>
   </div>
</aside>

// css
.site_menu {
  flex-shrink: 0;
  margin-right: 60px; // e.g.
  position: relative;
}

.site_menu_inner {
  position: sticky;
}
```