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


