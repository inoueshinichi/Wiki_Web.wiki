# CSSにおけるボックスモデルの定義

## 参考
+ 
+ 

## CSSボックスモデル
+ width/height + padding + border
+ `box-sizing`プロパティでpaddingとborderを無視する.(borderとpaddingの値は固定. 内部要素がサイズ変化する)
```
-----------------
|       tp      |
|    -------    |
| lp |     | rp |
|    |     |    |
|    -------    |
|       bp      |
-----------------
```

### list-style 
+ `list-style: url(path/to/img) position type;`
+ `list-style-image: url(path/to/img);`
+ `list-style-position: [center | left | right | top | bottom ];`
+ `list-style-type: {type};`

### text-decoration
+ `text-decoration: [none | underline | overline | line-through`]

### display
+ 横並びのボックスの表示形式
+ `display: [none | block | inline | inline-block | table | flex | grid ];`



