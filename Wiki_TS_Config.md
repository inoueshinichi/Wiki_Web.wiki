# TypeScriptの環境構築

## 参考
+ 
+ 

## 環境構築コマンド
+ `$ npm init -y`
+ `$ npm install —-save-dev typescript`
+ `$ npm install —-save-dev @types/node`
+ `$ npx tsc —-init`
+ `$ npx tsc [—-watch]`
+ `$ npx tsc —-showConfig`

### 備考
+ package.json内の”scripts”で指定するコマンドは、ローカルパッケージ(node_modules)に実行コマンドが存在しても`$ npx`を先頭につける必要はない.

## tsconfig.json
+ “type”: “module”の指定で、ライブラリインポート時に`*.ts, *.js`拡張子を指定せずにESModuleとして扱える. この際、CommonJS(require)は使えない.
+ ESModule設定下でCommonJS形式のライブラリをインポートするには、`*.cts`拡張子で保存する必要がある.
+ “module”: “esnext”や“nodenext”の指定かつpakcage.jsonで”type”: “module”と指定すると, ESModuleとしてソースコードが定義される. デフォルトは,”commonjs”.

### 備考
+ Node.jsの場合, package.jsonで”type”: “module”が指定されていれば、ソースコードをモジュールとして扱う。この設定に関わらず、`*.cjs`はスクリプト. `*.mjs`はモジュールとして扱われる.
+ TSの場合, ソースコードの中に`import`や`export`があると自動でモジュールとして認識される. (そうでない場合、スクリプトとして認識される)

## TS/JSのスクリプトとモジュール
+ HTMLのscript要素でJSをLoadする際にtype=“module”でモジュールとして扱われ、無指定でスクリプトと認識される. スクリプトの中で`import`や`export`を記述するとエラーになる.
 