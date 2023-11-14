# フレックスボックスレイアウトの要点

## 参考
+


### フレックスボックスレイアウト
+ フレックスボックス有効 `display: flex;` (横方向：左から右)
+ 主軸方向の各ボックスの配置設定 `justify-content: [flex-start | flex-end | center | space-between | space-around];`
+ 主軸方向に交差する方向の各ボックスの配置設定 `align-items: [flex-start | flex-end | center | baseline | stretch];`
+ 主軸方向の向きの設定 `flex-direction: [row | row-reverse | column | column-reverse ];
+ 折返しの設定 `flex-wrap: [nowrap | wrap];

```
HTML
<div class="flax-layout">
  <ul>
    <li>Box1</li>
    <li>Box2</li>
    <li>Box3</li>
  </ul>
</div>

CSS
display: flex;

           ↑ align-items
  -------------------
  |        |        |
  --------------------> justify-content
  |        |        |
  -------------------
           |
```
