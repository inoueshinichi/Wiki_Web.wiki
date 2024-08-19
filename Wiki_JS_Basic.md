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

## JSの関数は実引数の数が仮引数の数と異なっている場合無視する
+ `argument`: 引数を管理するオブジェクト. 
+ ↑ 関数内スコープでしか使用できない.
+ ↑ 関数呼び出しのタイミングで生成される.
+ `argument = [arg1, arg2, arg3, ..., argN]`
+ 規定値を持たない変数に実引数を与えない場合, undefinedになる
```
function getTrainingArea(base=10, height=5) {
  return base * height / 2;
}
console.log(getTrainingArea()) // 25

function show(x, y=1) {
  console.log(`x=${x}`)
  console.log(`y=${y}`)
}
show(1) // x=undefined, y=1
```

## 可変長引数を持つ関数
+ `...`で定義する. 配列と見なされる. C#のparamsと同じ
```
// e.g 1
function sum(...nums) {
  let result = 0
  for (let num of nums) {
    if (typeof num != 'number') throw Error('~')
    result += num
  }
  return result
}

// e.g 2 (printf: cライク)
function printf(format, ...args) {
  for (let i = 0; i < args.length; i++) {
    let pattern = new RegExp('\\{${i}\\}, 'g')
    format = format.replaceAll(pattern, args[i])
  }
  console.log(format)
}
printf("こんにちは, {0}さん, 私は{1}です", 'Tiny', 'Tank')
```

## スプレッド構文による実引数の展開
+ 配列ライクオブジェクトは(for...of)で処理が可能.
+ ↑ ... スプレッド構文で事前に展開する.
```
// JS
Math.max(15,-3,78,1) // 78
Math.max([15,-3,78,1]) // NAN
Math.max(...[15,-3,78,1]) // 78
```

## 関数の擬似名前付き仮引数
+ JSに名前つき引数の構文は存在しない
+ 代わりにObject{...}から特定のプロパティを取り出すことで擬似的に実現する
+ 分割代入ができる
```
function showDialog({
  content="",
  title="My Dialog",
  width = 100,
  height = 100,
  position = 'center',
  modal = false,
}) {
  ...
}
showDialog({content: 'ダイアログ', modal: true})

function show({name}) {
  console.log(name)
}
let member = {
  mid: 'Zip',
  name: 'Tiny-Tank',
  address: 'What it's up? I don't have to tell you mine',
}
show(member) // Tiny-Tank
```

## 再帰関数
```
function factorial(n) {
  if (n !== 0) {
    return n * factorial(n-1)
  }
  return 1
}
```

## 高階関数
```
function arrayWalk(data, callback) {
  for (let [key, value] of data.entries()) {
    callback(key, value)
  }
}

function showElement(k, v) {
  console.log(`${k}:${v}`)
}

let list = [1,2,4,8,16,32]
arrayWalk(list, showElement)
```

## タグ付きテンプレート文字列
+ 引数：テンプレート文字列
+ 埋め込む変数

```
function escapeHtml(str) {
  if (!str) return ''
  str = str.replaceAll(/&/g, '&amp')
  str = str.replaceAll(/</g, '&lt')
  str = str.replaceAll(/>/g, '&gt')
  str = str.replaceAll(/"/g, '&quat')
  str = str.respaceAll(/'/g, '&#39')
  return str
}

function e(templates, ...values) {
  let result = ''
  for (let [i, temp] of templates.entries()) {
    result += temp + escapeHtml(values[i])
  }
  return result
}

// テンプレート文字列をエスケープ処理する
let name = '<"Mario" &\ 'Luigi'>'
e`こんにちは, ${name}さん` // こんにちは, &gt;&quat;Mario&quat; &amp;&#39Luigi&#39;&gt;さん
```

## raw文字
+ String.raw()メソッド
+ Windowsパスの`\\`区切りで活躍する
+ `\xx`をエスケープしない
```
// 通常の文字列
console.log("C:\\data\\js\\book")

// raw文字列
console.log(String.raw("C:\data\js\book"))
```

## クロージャ
+ 状態を持った関数. つまりインスタンスの代替構文.
+ ローカル変数を参照する関数を戻り値にする.
+ 関数内関数がclosure関数の外部スコープに飛び出しても, 関数内の変数の参照が継続しているのでクロージャ関数は有効.
```
function factoryClosure(init) {
  let counter = init
  return function closure() {
    return counter++
  }
}

let myClosure = factoryClosure(5)
console.log(myClosure()) // 6
console.log(myClosure()) // 7
console.log(myClosure()) // 8

let myBigClosure = factoryClosure(100)
console.log(myBigClosure()) // 101
console.log(myBigClosure()) // 102
console.log(myBigClosure()) // 103
```

## 非同期処理

### Promiseオブジェクト
+ 非同期で処理した際に状態が未確定のオブジェクト

#### 3つの状態を持つ
1. unsettled (未確定)
2. resolve (OK)
3. reject (NG)
+ 2と3はsettled状態(確定)
```
let executor = (resolve, reject) => {
  // ここまでは同期的に動く
  if (...) {
    resolve(data)
  } else {
    reject(error)
  }
}

let p = new Promise(executor)

p.then((data) {
  return processed_data
})
.catch((error) {
  ...
})
.finally(() {
  console.log("後始末をここで行う")
})

// 実引数を自乗する非同期関数
function asyncSquared(value) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      // Number型であればresolve
      if (typeof value === 'number') {
        resolve(value**2)
      } else {
        reject("２乗できませんでした")
      }
    }, 3, 500)
  })
}
```

#### Promiseに関わるメソッド
+ all([p1,p2,...]) : すべてのPromiseがresolveすると開始
+ allSettled([p1,p2,...]) : 結果を問わずすべてのPromiseが実行すると開始
+ rase([p1,p2,...]) : どれかのPromiseが結果を問わず実行すると開始
+ any([p1,p2,...]) : どれかのPromiseがresolveすると開始

### async/await
+ Promiseのthen/catch/finaryを簡潔に記述する
+ Promiseのcatch/finaryは, `try{ ... } catch { ... } finally { ... }`構文を使う
+ awaitは, async関数内で待機を発生させるので注意.

```
// シリーズで実行するので遅い
async function series() {
  let ret1 = await asyncSquared(1) // 1
  let ret2 = await asyncSquared(2) // 4
  let ret3 = await asyncSquared(3) // 9
  return ret1 + ret2 + ret3
}

// パラレルで実行するので速い
async function parallel() {
  let retList = Promise.all([
    asyncSquired(1), asyncSquired(2), asyncSquired(3)
  ])
  await retList
  let result = 0
  for (let ret of retList) {
    result += ret
  }
  return result
}
```

## 非同期ジェネレータ
```
async function* getCount(...urlList) {
  for (let url of list) {
    let result = await fetch(url)
    yield result.json()
  }
}

async function main() {
  for await (let jsonData of getCount(...urlList])) {
    ...
  }
}
```