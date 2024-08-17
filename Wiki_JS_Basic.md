# JSの基本構文

## 参考
+ 
+ 

## 関数定義
1. functionコンストラクタ
2. 関数リテラル
3. アロー関数

### functionコンストラクタ
+ メリット: 引数や関数名を文字列で定義できることがメリット
+ グローバルスコープにひもづく
+ `new Function(arg1, arg2, ...,body)
+ argN: 引数
+ body: 関数本体
```
let getTrainingArea = new Function('base', 'height', 'return base * height / 2')
```

### 関数リテラル
+ JSにおいて関数リテラルは, どこで定義してもファイルのお先頭で定義されたと見なされる.
+ 上記を巻き上げ(hoist)と呼ぶ.
```
let getTrainingArea = function (base, height) {
  return base * height / 2
}
```

### アロー関数
+ this, super, argumentを外のスコープキャプチャできるので便利.
+ Generatorのyield文が使えない
```
let getTrainingArea = (base, height) => {
  return base * height / 2
}

let getShortTrainingArea = (base, height) => base * height / 2

let getCircleArea = radius => (radius**2) * Math.PI

let func = () => ({ foo: 'bar' })


```

## 末尾のカンマは許容[ES2017]
```
function func(arg1,
              arg2,
              arg3,) {
  ...
  return ret
}
```

## var命令はスコープが常にグローバル
+ var変数をトップレベルで定義するとglobalオブジェクト(window@ブラウザ/global@NodeJS)のプロパティになる
+ var/let宣言を外した変数は常にグローバルなスコープ.
```
// let
{
  let scope = "hoge"
}

// var
{
  var g_scope = "this is global variable"
}
console.log(g_scope)
```

## 即時関数
```
(function () {
  var scope = 'hoge'
  console.log(scope) // hoge
}).call(this) // 即時実行

console.log(scope) // エラー undefined
```

## 連鎖代入は中間変数のスコープがGlobalになるので使わない
```
function checkScope() {
  let x = y = 13; // x = (y = 13)
}
checkScope()
console.log(y) // yがGlobal変数になってしまっている.
```

## new Function()による関数オブジェクトはGlobalスコープになる
```
let scope = 'Global Scope'

function checkScope() {
  let scope = 'BlockScope'
  let f_let = function () { return scope }
  console.log(f_let()) // BlockScope
  
  let g_scope = 'GlobalScope'
  let f_glb = new Function('return g_scope')
}
checkScope()
console.log(f_glb()) // GlobalScope
```

