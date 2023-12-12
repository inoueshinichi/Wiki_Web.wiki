# Web開発環境の設定
+ Node.jsでは, `*.mjs`でES, `*.cjs`or`*.js`でCommonJSと認識する.
+ TypeScriptは, CommonJSとEcmaScriptの両方を使える. 
+ Webpackでは, ファイル内に`import/export`が存在するとESと認識する.
+ Webpackでは, ファイル内に`module.exports = { ... }`が存在するとエラーとなる.
+ Webpackでは, `const lib = require("lib");`構文があるファイルは, CommonJSと認識する.
+ Babelは, WebpackのLoaderとして取り込む. `.babelrc`は使わない.
+ `package.json`,`tfconfig.json`,`webpack.config.js`の3ファイルで環境を創る.



## 参考
+

## TS`tfconfig.json`の設定

| 設定項目 | 内容 |
| :-- | :-- |
| module | `CommonJS` : CommonJS, `ES202X` : EcmaScript |

## JS`package.json`の設定

| 設定項目 | 内容 |
| :-- | :-- |
| type | `commonjs` : CommonJS, `module` : EcmaScript |


## TS/JS/Babel/Webpack/React/Nodeを用いたデファクトスタンダード設定
```
// フォルダ構成
ws
 |- public
 |       |- index.html
 |       |- static
 |               |- css
 |               |- js
 |                   |- bundle1.js
 |                   |- bundle2.js
 |                   |- bundle3.js
 |- src
 |    |- src1.ts
 |    |- src2.ts
 |
 |- dst
 |    |- src1.js
 |    |- src2.js
 |
 |- package.json
 |- package-lock.json
 |- webpack.config.json
 |- tfconfig.json
```

### JSライブラリの設定

#### npmでインストールするパッケージ

##### babel関連 
+ `@babel/core` (--save-dev)
+ `@babel/preset-env` (--save-dev)
+ `@babel/preset-react` (--save-dev)

##### webpack関連
+ `webpack` (--save-dev)
+ `webpack-cli` (--save-dev)
+ `babel-loader` (--save-dev)
+ `css-loader` (--save-dev)
+ `style-loader` (--save-dev)
+ `sass` (--save-dev)
+ `sass-loader` (--save-dev)

##### react関連
+ `react` (--save)
+ `react-dom` (--save)
+ `@types/react` (--save-dev)
+ `@types/react-dom` (--save-dev)

##### node関連
+ `@types/node` (--save-dev)

##### typescript関連
+ `typescript` (--save)