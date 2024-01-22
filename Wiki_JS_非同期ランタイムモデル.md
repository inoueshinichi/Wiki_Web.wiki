# JSの非同期ランタイムモデルの理解

## 参考
+


## ランタイム(V8エンジン)モデル
ランタイムモデルを理解することで, Promiseチェーンにおけるthenメソッドや<br>
async関数内のawait式で分割された後続処理の実行タイミングを理解することができる.<br>

### 内部構造
![JS_非同期ランタイムモデル_1](https://github.com/inoueshinichi/Wiki_Web/assets/13689269/6e9147aa-7d7e-41c5-a891-46d3848c8d76)

![JS_非同期ランタイムモデル_2](https://github.com/inoueshinichi/Wiki_Web/assets/13689269/06e08b30-cbbe-44ed-a683-1af11e3948a9)

![JS_非同期ランタイムモデル_3](https://github.com/inoueshinichi/Wiki_Web/assets/13689269/c8e94296-c333-498e-baa9-b95b29b2cae4)

![JS_非同期ランタイムモデル_4](https://github.com/inoueshinichi/Wiki_Web/assets/13689269/c8d34451-9872-481b-aa51-44538514e52e)


