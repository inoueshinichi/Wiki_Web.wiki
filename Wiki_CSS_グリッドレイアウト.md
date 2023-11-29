# グリッドレイアウト
+ フレックスボックスレイアウトとグリッドレイアウトは異なる概念

## 参考
+
+

## 親要素のグリッドレイアウト定義
+ `display: grid;`
+ `grid-template-rows[columns]: 100px 100px 100px;`
+ `grid-template-rows[columns]: repeat(3, 100px);`
+ `grid-template-rows[columns]: repeat(auto-fit, 100px);` // 自動で折り返す. 便利.
+ `grid-template-rows[columns]: 1fr 2fr 1fr;` // 1/4 1/2 1/4

## 子要素のグリッドレイアウト定義
+ `column-gap: 10px;`
+ `row-gap: 10px;`
+ `grid-column-start: 1;`
+ `grid-column-end: 4;`
+ `grid-row-start: 2;`
+ `grid-row-end: 4;`


### フレックスボックスレイアウトとグリッドレイアウトの差異
```
  Flex Box Layout
  1. どこかで折り返すことになる.
  2. 基本は一列のリスト
  -------------------------------------
  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
  -------------------------------------
        ↓ 折返しを定義
  -------------
  | 1 | 2 | 3 |
  -------------
  | 4 | 5 | 6 |
  -------------
  | 7 | 8 | 9 |
  -------------

  Grid Box Layout
  1. 先に区画を決めてしまう.
  2. 折返しという概念はない.
  3. 値が格納されない区画は空白になるが, 区画自体は消えない
  4. 初期に定義した区画を複数使って区画を拡張できる
  -------------
  | 1 | 2 | 3 |
  -------------
  | 4 | 5 | 6 |
  -------------
  | 7 | 8 | 9 |
  -------------
        ↓ 区画拡張
  -------------
  |     1     |
  -------------
  |   | 3 | 4 |
  - 2 ---------
  |   | 5 | 6 |
  -------------
```

#### フレックスボックスレイアウト
```
// HTML
  <div class="container"> // 親要素
    <div class="item1">item1</div> // 子要素
    <div class="item2">item2</div> // 子要素
    ...
    <div class="item9">item9</div> // 子要素
  </div>

// CSS
  // 親要素
  .container {
    display: flex; // フレックスボックスレイアウト定義
    flex-direction: row; // 主軸は水平方向
    justify-content: space-around; // 均等配置
    flex-wrap: wrap; // 画面サイズに追従して折返しを行う
  }

  // 子要素
  .container div {
    align-items: stretch; // 子要素は副軸方向いっぱいに広げる
  }
```

#### グリッドボックスレイアウト
```
// HTML
  <div class="container"> // 親要素
    <div class="item1">item1</div> // 子要素
    <div class="item2">item2</div> // 子要素
    <div class="item3">item3</div> // 子要素
    <div class="item4">item4</div> // 子要素
    <div class="item5">item5</div> // 子要素
    <div class="item6">item6</div> // 子要素
    // <div class="item7">item7</div> // 子要素
    // <div class="item8">item8</div> // 子要素
    // <div class="item9">item9</div> // 子要素
  </div>

// CSS
  .container {
    display: grid; // グリッドボックスレイアウトの定義
    grid-template-columns: repeat(3/*回数*/, 100px/*列幅*/);
    grid-template-rows: repeat(3/*回数*/, 100px/*行幅*/);
    column-gap: 20px; // 列間の幅を決める
    row-gap: 20px; // 行間の幅を決める
  }

  .container .item1 {
    grid-column-start: 1; // 要素間の区切りを示すインデックスなので注意. 
    grid-column-end: 4; // 必ず(要素数 + 1)になる. |[1] 1 |[2] 2 |[3] 3 |[4]
  }

  .container .item2 {
    grid-row-start: 2;
    grid-row-end: 4;
  }

  .container .item3 {
  
  }
  
  .container .item4 {
  
  }

  .container .item5 {
    
  }

  .container .item6 {
  
  }

  //.container .item7 {
  //
  //}

  //.container .item8 {
  //
  //}

  //.container .item9 {
  //
  //}
```