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

## ポイント
+ package.json内の”scripts”で指定するコマンドは、ローカルパッケージ(node_modules)に実行コマンドが存在しても`$ npx`を先頭につける必要はない.