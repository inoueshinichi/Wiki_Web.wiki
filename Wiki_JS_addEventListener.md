# JSのaddEventListner()メソッド

## 参考
+ 
+ 

## addEventListener
`element.addEventListener(type, listener[, options])`
+ options: falseで標準動作. もしくは, `{ k: v }`形式で特定の値を入力

### options
+ capture: captureフェーズでリスナーを実行. (options: trueと同義)
+ once: 初回イベントのみでリスナーを実行.
+ passive: passiveフェーズでリスナーを実行.

