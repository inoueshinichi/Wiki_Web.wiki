# Web開発環境の設定 (JS,TS,Babel,Webpack,Node,React,Electron)

## 要点
+ Node.jsでは, `*.mjs`でES, `*.cjs`or`*.js`でCommonJSと認識する.
+ TypeScriptは, CommonJSとEcmaScriptの両方を使える. 
+ Webpackでは, ファイル内に`import/export`が存在するとESと認識する.
+ Webpackでは, ファイル内に`module.exports = { ... }`が存在するとエラーとなる.
+ Webpackでは, `const lib = require("lib");`構文があるファイルは, CommonJSと認識する.
+ Babelは, `babel.config.js`で設定する.
+ Webpackに`babel-loader`を通じて, `babel.config.js`の設定を注入する.
+ `package.json`,`tfconfig.json`,`webpack.config.js`の3ファイルで環境を創る.
+ `$ npx tsc --init`でtsconfig.jsonを作成&初期化.
+ `$ npx tsc`or`npx tsc --watch`でTSをJSにトランスパイル.

### Electron環境構築の特異性
+ メインプロセスはNode環境と同じなので, CommonJSで作成する. -> バックエンド
+ レンダラープロセスはBrowser環境と同じなので, EcmaScriptで作成する. -> フロントエンド
+ srcをメインプロセス(src/app)とレンダラープロセス(src/renderer)に分ける.
+ TS設定ファイルをメインプロセス用(tfconfig.app.json)とレンダラープロセス用(tfconfig.json)に分ける.

## 参考
+


## TS/JS/Babel/Webpack/React/Node/Electronを用いたデファクトスタンダード設定
```
// フォルダ構成
ws
 |- public
 |       |- index1.html // Electron環境や複数静的ファイルを持つフロントエンド構成の場合は, レンダリング用HTMLの粒度を制御する
 |       |- index2.html
 |       |- index3.html
 |       |- static
 |               |- css
 |               |- js
 |                   |- bundle1.js // Webpackでbundleの粒度を制御する
 |                   |- bundle1.LISENCE.txt
 |                   |- bundle1.js.map
 |                   |- ~
 |                   |- bundle2.js // 分割したbundleファイルを動的importすると描画時のロード時間の短縮につながる.
 |                   |- bundle2.LISENCE.txt
 |                   |- bundle2.js.map
 |                   |- ~
 |                   |- bundle3.js
 |                   |- bundle3.LISENCE.txt
 |                   |- bundle3.js.map
 |- src
 |    |- bundle1
 |    |        |- src1-1.ts
 |    |        |- src1-2.ts
 |    |- bundle2
 |             |- src2-1.ts
 |             |- src2-2.ts           
 |    
 |    // Electronの場合は, メインプロセス(app)とレンダラープロセス(renderer)でフォルダを分ける. そして, preload.tsファイルを追加する.
 |    |- app
 |    |    |- main_clipboard.ts
 |    |
 |    |- renderer
 |    |         |- index_clipboard.ts
 |    |
 |    |- preload.ts (レンダラープロセス(Browser)側のwindow配下のプロパティをここで定義して, メインプロセス(Node)側との通信セキュリティを高める)
 |
 |- dst
 |    |- src1.js
 |    |- src2.js
 |    // Electronの場合は, メインプロセス(app)とレンダラープロセス(renderer)でフォルダを分ける. そして, preload.tsファイルを追加する.
 |    |- app
 |    |    |- main_clipboard.js
 |    |
 |    |- renderer
 |    |         |- index_clipboard.js
 |    |
 |    |- preload.ts
 |
 |- package.json
 |- package-lock.json
 |- webpack.config.js
 |- tfconfig.json (フロントエンド/バックエンドの一般的なTS設定ファイル)
 |- postcss.config.json
 |- babel.config.js
 |~~~
 |- tfconfig.app.json (※Electronの場合. メインプロセス用)
 |- tfconfig.json (※Electronの場合, レンダラープロセス用)
```

### JSライブラリの設定

#### npmでインストールするパッケージ

##### babel関連 
+ `@babel/core` (--save-dev)
+ `@babel/preset-env` (--save-dev)
+ `@babel/preset-react` (--save-dev)
+ `@babel/preset-typescript` (--save-dev)

##### sass関連
+ `sass` (--save-dev)

##### postcss関連
+ `postcss` (--save-dev)

##### typescript関連
+ `typescript` (--save-dev)
+ `@types/node` (--save-dev)

##### webpack関連
+ `webpack` (--save-dev)
+ `webpack-cli` (--save-dev)
+ `babel-loader` (--save-dev)
+ `css-loader` (--save-dev)
+ `style-loader` (--save-dev)
+ `sass-loader` (--save-dev)
+ `ts-loader` (--save-dev)
+ `postcss-loader` (--save-dev)

##### react関連
+ `react` (--save)
+ `react-dom` (--save)
+ `@types/react` (--save-dev)
+ `@types/react-dom` (--save-dev)




##### electron関連
+ `electron` (--save)


### tsconfig.json(フロントエンド/バックエンドの一般的なTS設定ファイル)の設定
+ `npx tsc --init`でtsconfig.jsonを生成（必要に応じて編集)
```
{
  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig to read more about this file */

    /* Projects */
    // "incremental": true,                              /* Save .tsbuildinfo files to allow for incremental compilation of projects. */
    // "composite": true,                                /* Enable constraints that allow a TypeScript project to be used with project references. */
    // "tsBuildInfoFile": "./.tsbuildinfo",              /* Specify the path to .tsbuildinfo incremental compilation file. */
    // "disableSourceOfProjectReferenceRedirect": true,  /* Disable preferring source files instead of declaration files when referencing composite projects. */
    // "disableSolutionSearching": true,                 /* Opt a project out of multi-project reference checking when editing. */
    // "disableReferencedProjectLoad": true,             /* Reduce the number of projects loaded automatically by TypeScript. */

    /* Language and Environment */
    "target": "es2020",                                  /* Set the JavaScript language version for emitted JavaScript and include compatible library declarations. */
    "lib": ["dom", "dom.iterable", "esnext"],            /* Specify a set of bundled library declaration files that describe the target runtime environment. */
    "jsx": "react-jsx",                                  /* Specify what JSX code is generated. */
    // "experimentalDecorators": true,                   /* Enable experimental support for legacy experimental decorators. */
    // "emitDecoratorMetadata": true,                    /* Emit design-type metadata for decorated declarations in source files. */
    // "jsxFactory": "",                                 /* Specify the JSX factory function used when targeting React JSX emit, e.g. 'React.createElement' or 'h'. */
    // "jsxFragmentFactory": "",                         /* Specify the JSX Fragment reference used for fragments when targeting React JSX emit e.g. 'React.Fragment' or 'Fragment'. */
    // "jsxImportSource": "",                            /* Specify module specifier used to import the JSX factory functions when using 'jsx: react-jsx*'. */
    // "reactNamespace": "",                             /* Specify the object invoked for 'createElement'. This only applies when targeting 'react' JSX emit. */
    // "noLib": true,                                    /* Disable including any library files, including the default lib.d.ts. */
    // "useDefineForClassFields": true,                  /* Emit ECMAScript-standard-compliant class fields. */
    // "moduleDetection": "auto",                        /* Control what method is used to detect module-format JS files. */

    /* Modules */
    "module": "ESNext",                                /* Specify what module code is generated. */
    // "rootDir": "./",                                  /* Specify the root folder within your source files. */
    "moduleResolution": "node10",                     /* Specify how TypeScript looks up a file from a given module specifier. */
    // "baseUrl": "./",                                  /* Specify the base directory to resolve non-relative module names. */
    // "paths": {},                                      /* Specify a set of entries that re-map imports to additional lookup locations. */
    // "rootDirs": [],                                   /* Allow multiple folders to be treated as one when resolving modules. */
    // "typeRoots": [],                                  /* Specify multiple folders that act like './node_modules/@types'. */
    // "types": [],                                      /* Specify type package names to be included without being referenced in a source file. */
    // "allowUmdGlobalAccess": true,                     /* Allow accessing UMD globals from modules. */
    // "moduleSuffixes": [],                             /* List of file name suffixes to search when resolving a module. */
    // "allowImportingTsExtensions": true,               /* Allow imports to include TypeScript file extensions. Requires '--moduleResolution bundler' and either '--noEmit' or '--emitDeclarationOnly' to be set. */
    // "resolvePackageJsonExports": true,                /* Use the package.json 'exports' field when resolving package imports. */
    // "resolvePackageJsonImports": true,                /* Use the package.json 'imports' field when resolving imports. */
    // "customConditions": [],                           /* Conditions to set in addition to the resolver-specific defaults when resolving imports. */
    // "resolveJsonModule": true,                        /* Enable importing .json files. */
    // "allowArbitraryExtensions": true,                 /* Enable importing files with any extension, provided a declaration file is present. */
    // "noResolve": true,                                /* Disallow 'import's, 'require's or '<reference>'s from expanding the number of files TypeScript should add to a project. */

    /* JavaScript Support */
    "allowJs": true,                                  /* Allow JavaScript files to be a part of your program. Use the 'checkJS' option to get errors from these files. */
    // "checkJs": true,                                  /* Enable error reporting in type-checked JavaScript files. */
    // "maxNodeModuleJsDepth": 1,                        /* Specify the maximum folder depth used for checking JavaScript files from 'node_modules'. Only applicable with 'allowJs'. */

    /* Emit */
    // "declaration": true,                              /* Generate .d.ts files from TypeScript and JavaScript files in your project. */
    // "declarationMap": true,                           /* Create sourcemaps for d.ts files. */
    // "emitDeclarationOnly": true,                      /* Only output d.ts files and not JavaScript files. */
    // "sourceMap": true,                                /* Create source map files for emitted JavaScript files. */
    // "inlineSourceMap": true,                          /* Include sourcemap files inside the emitted JavaScript. */
    // "outFile": "./",                                  /* Specify a file that bundles all outputs into one JavaScript file. If 'declaration' is true, also designates a file that bundles all .d.ts output. */
    "outDir": "./dst",                                   /* Specify an output folder for all emitted files. */
    // "removeComments": true,                           /* Disable emitting comments. */
    // "noEmit": true,                                   /* Disable emitting files from a compilation. */
    // "importHelpers": true,                            /* Allow importing helper functions from tslib once per project, instead of including them per-file. */
    // "importsNotUsedAsValues": "remove",               /* Specify emit/checking behavior for imports that are only used for types. */
    // "downlevelIteration": true,                       /* Emit more compliant, but verbose and less performant JavaScript for iteration. */
    // "sourceRoot": "",                                 /* Specify the root path for debuggers to find the reference source code. */
    // "mapRoot": "",                                    /* Specify the location where debugger should locate map files instead of generated locations. */
    // "inlineSources": true,                            /* Include source code in the sourcemaps inside the emitted JavaScript. */
    // "emitBOM": true,                                  /* Emit a UTF-8 Byte Order Mark (BOM) in the beginning of output files. */
    // "newLine": "crlf",                                /* Set the newline character for emitting files. */
    // "stripInternal": true,                            /* Disable emitting declarations that have '@internal' in their JSDoc comments. */
    // "noEmitHelpers": true,                            /* Disable generating custom helper functions like '__extends' in compiled output. */
    // "noEmitOnError": true,                            /* Disable emitting files if any type checking errors are reported. */
    // "preserveConstEnums": true,                       /* Disable erasing 'const enum' declarations in generated code. */
    // "declarationDir": "./",                           /* Specify the output directory for generated declaration files. */
    // "preserveValueImports": true,                     /* Preserve unused imported values in the JavaScript output that would otherwise be removed. */

    /* Interop Constraints */
    // "isolatedModules": true,                          /* Ensure that each file can be safely transpiled without relying on other imports. */
    // "verbatimModuleSyntax": true,                     /* Do not transform or elide any imports or exports not marked as type-only, ensuring they are written in the output file's format based on the 'module' setting. */
    // "allowSyntheticDefaultImports": true,             /* Allow 'import x from y' when a module doesn't have a default export. */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules. This enables 'allowSyntheticDefaultImports' for type compatibility. */
    // "preserveSymlinks": true,                         /* Disable resolving symlinks to their realpath. This correlates to the same flag in node. */
    "forceConsistentCasingInFileNames": true,            /* Ensure that casing is correct in imports. */

    /* Type Checking */
    "strict": true,                                      /* Enable all strict type-checking options. */
    // "noImplicitAny": true,                            /* Enable error reporting for expressions and declarations with an implied 'any' type. */
    // "strictNullChecks": true,                         /* When type checking, take into account 'null' and 'undefined'. */
    // "strictFunctionTypes": true,                      /* When assigning functions, check to ensure parameters and the return values are subtype-compatible. */
    // "strictBindCallApply": true,                      /* Check that the arguments for 'bind', 'call', and 'apply' methods match the original function. */
    // "strictPropertyInitialization": true,             /* Check for class properties that are declared but not set in the constructor. */
    // "noImplicitThis": true,                           /* Enable error reporting when 'this' is given the type 'any'. */
    // "useUnknownInCatchVariables": true,               /* Default catch clause variables as 'unknown' instead of 'any'. */
    // "alwaysStrict": true,                             /* Ensure 'use strict' is always emitted. */
    // "noUnusedLocals": true,                           /* Enable error reporting when local variables aren't read. */
    // "noUnusedParameters": true,                       /* Raise an error when a function parameter isn't read. */
    // "exactOptionalPropertyTypes": true,               /* Interpret optional property types as written, rather than adding 'undefined'. */
    // "noImplicitReturns": true,                        /* Enable error reporting for codepaths that do not explicitly return in a function. */
    // "noFallthroughCasesInSwitch": true,               /* Enable error reporting for fallthrough cases in switch statements. */
    // "noUncheckedIndexedAccess": true,                 /* Add 'undefined' to a type when accessed using an index. */
    // "noImplicitOverride": true,                       /* Ensure overriding members in derived classes are marked with an override modifier. */
    // "noPropertyAccessFromIndexSignature": true,       /* Enforces using indexed accessors for keys declared using an indexed type. */
    // "allowUnusedLabels": true,                        /* Disable error reporting for unused labels. */
    // "allowUnreachableCode": true,                     /* Disable error reporting for unreachable code. */

    /* Completeness */
    // "skipDefaultLibCheck": true,                      /* Skip type checking .d.ts files that are included with TypeScript. */
    "skipLibCheck": true                                 /* Skip type checking all .d.ts files. */
  },
  "include": [
    "./src/**/*.ts",
    "./src/**/*.tsx"
  ]
```

### Babelの設定(babel.config.js)
+
```
module.exports = {
    "presets": [ 
        "@babel/preset-env",
        "@babel/preset-react",
        "@babel/preset-typescript"
     ]
}
```

### Webpackの設定(webpack.config.js)
```
// Reactの変換設定
const path = require('path');
const webpack = require('webpack');

module.exports = {
  // モード値を production に設定すると最適化
  mode: 'development', // "production" | "development" | "none"

  // development に設定するとソースマップ有効でJSファイルが出力される
  devtool: "source-map", // *.js.mapが出力される

  // バンドルする粒度を制御
  entry: {
      bundle1: path.join(__dirname, 'dst', 'bundle1', 'src1-1.js'),
      bundle2: path.join(__dirname, 'dst', 'bundle2', 'src2-1.js'),
  },

  output: {
      path: path.join(__dirname, "public", "static", "js"),
      filename: '[name].js'
    },

  module: {
    rules: [
      // JSの場合
      {
        test: /\.js[x]?$/, 
        use: 'babel-loader',
        exclude: [
          /node_modules/, 
          /src\//,
          /dst\//
        ]
      },
      // TSの場合
      {
        test: /\.ts[x]?$/,
        use: 'ts-loader',
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      },
      // CSSの場合
      {
        test: /\.css$/,
        use: [
          'style-loader',
          'css-loader'
        ],
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      },
      // SASSの場合
      {
        test: /\.sass$/,
        use: [
          'style-loader',
          'css-loader',
          'sass-loader'
        ],
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      }
    ]
  },

  target: 'node',

    resolve: {
        extensions: [".js", ".jsx"]
    },

    plugins: []
}
```

## Electron環境の設定
+ Electron環境の設定は, 一般のフロントエンドとバックエンドを混ぜるので特殊な開発環境を構築しなければならない

### package.json(※Electronの場合, scriptをメインプロセス用とレンダラープロセス用に分ける)
```
{
  "private": true,
  "name": "sample_app_with_ts",
  "version": "1.0.0",
  "description": "Electronではじめるデスクトップ開発(TypeScript)",
  "main": "./dst/app/main_clipboard.js",
  "scripts": {
    "start": "npx electron .",
    "build-app": "npx tsc -p tsconfig.app.json",
    "build-renderer": "npx tsc -p tsconfig.json",
    "bundle": "npx webpack",
    "build-watch": "npx tsc --watch",
    "bundle-watch": "npx webpack --watch",
    "lint": "npx ts-lint",
    "test": "npx ts-jest"
  },
  "author": "inoue.shinichi.1800@gmail.com",
  "license": "ISC",
  
  ~~~ devDependenciesとdependenciesは(略) ~~~
}
```

### tfconfig.app.json(※Electronの場合. メインプロセス用)の設定
+ メインプロセス側は, CommonJSで作成する -> "module": "CommonJS"
+ preload.tsを読み込む設定 -> include: [ "./src/preload.ts" ]
```
{
  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig to read more about this file */

    /* Projects */
    // "incremental": true,                              /* Save .tsbuildinfo files to allow for incremental compilation of projects. */
    // "composite": true,                                /* Enable constraints that allow a TypeScript project to be used with project references. */
    // "tsBuildInfoFile": "./.tsbuildinfo",              /* Specify the path to .tsbuildinfo incremental compilation file. */
    // "disableSourceOfProjectReferenceRedirect": true,  /* Disable preferring source files instead of declaration files when referencing composite projects. */
    // "disableSolutionSearching": true,                 /* Opt a project out of multi-project reference checking when editing. */
    // "disableReferencedProjectLoad": true,             /* Reduce the number of projects loaded automatically by TypeScript. */

    /* Language and Environment */
    "target": "ES2020",                                  /* Set the JavaScript language version for emitted JavaScript and include compatible library declarations. */
    "lib": ["dom", "dom.iterable", "esnext"],            /* Specify a set of bundled library declaration files that describe the target runtime environment. */
    "jsx": "react-jsx",                                  /* Specify what JSX code is generated. */
    // "experimentalDecorators": true,                   /* Enable experimental support for legacy experimental decorators. */
    // "emitDecoratorMetadata": true,                    /* Emit design-type metadata for decorated declarations in source files. */
    // "jsxFactory": "",                                 /* Specify the JSX factory function used when targeting React JSX emit, e.g. 'React.createElement' or 'h'. */
    // "jsxFragmentFactory": "",                         /* Specify the JSX Fragment reference used for fragments when targeting React JSX emit e.g. 'React.Fragment' or 'Fragment'. */
    // "jsxImportSource": "",                            /* Specify module specifier used to import the JSX factory functions when using 'jsx: react-jsx*'. */
    // "reactNamespace": "",                             /* Specify the object invoked for 'createElement'. This only applies when targeting 'react' JSX emit. */
    // "noLib": true,                                    /* Disable including any library files, including the default lib.d.ts. */
    // "useDefineForClassFields": true,                  /* Emit ECMAScript-standard-compliant class fields. */
    // "moduleDetection": "auto",                        /* Control what method is used to detect module-format JS files. */

    /* Modules */
    "module": "CommonJS",                                /* Specify what module code is generated. */
    "rootDir": "./src",                                  /* Specify the root folder within your source files. */
    "moduleResolution": "node10",                        /* Specify how TypeScript looks up a file from a given module specifier. */
    // "baseUrl": "./",                                  /* Specify the base directory to resolve non-relative module names. */
    // "paths": {},                                      /* Specify a set of entries that re-map imports to additional lookup locations. */
    // "rootDirs": [],                                   /* Allow multiple folders to be treated as one when resolving modules. */
    // "typeRoots": [],                                  /* Specify multiple folders that act like './node_modules/@types'. */
    // "types": [],                                      /* Specify type package names to be included without being referenced in a source file. */
    // "allowUmdGlobalAccess": true,                     /* Allow accessing UMD globals from modules. */
    // "moduleSuffixes": [],                             /* List of file name suffixes to search when resolving a module. */
    // "allowImportingTsExtensions": true,               /* Allow imports to include TypeScript file extensions. Requires '--moduleResolution bundler' and either '--noEmit' or '--emitDeclarationOnly' to be set. */
    // "resolvePackageJsonExports": true,                /* Use the package.json 'exports' field when resolving package imports. */
    // "resolvePackageJsonImports": true,                /* Use the package.json 'imports' field when resolving imports. */
    // "customConditions": [],                           /* Conditions to set in addition to the resolver-specific defaults when resolving imports. */
    // "resolveJsonModule": true,                        /* Enable importing .json files. */
    // "allowArbitraryExtensions": true,                 /* Enable importing files with any extension, provided a declaration file is present. */
    // "noResolve": true,                                /* Disallow 'import's, 'require's or '<reference>'s from expanding the number of files TypeScript should add to a project. */

    /* JavaScript Support */
    "allowJs": true,                                  /* Allow JavaScript files to be a part of your program. Use the 'checkJS' option to get errors from these files. */
    // "checkJs": true,                                  /* Enable error reporting in type-checked JavaScript files. */
    // "maxNodeModuleJsDepth": 1,                        /* Specify the maximum folder depth used for checking JavaScript files from 'node_modules'. Only applicable with 'allowJs'. */

    /* Emit */
    // "declaration": true,                              /* Generate .d.ts files from TypeScript and JavaScript files in your project. */
    // "declarationMap": true,                           /* Create sourcemaps for d.ts files. */
    // "emitDeclarationOnly": true,                      /* Only output d.ts files and not JavaScript files. */
    "sourceMap": true,                                /* Create source map files for emitted JavaScript files. */
    // "inlineSourceMap": true,                          /* Include sourcemap files inside the emitted JavaScript. */
    // "outFile": "./",                                  /* Specify a file that bundles all outputs into one JavaScript file. If 'declaration' is true, also designates a file that bundles all .d.ts output. */
    "outDir": "./dst",                                   /* Specify an output folder for all emitted files. */
    // "removeComments": true,                           /* Disable emitting comments. */
    // "noEmit": true,                                   /* Disable emitting files from a compilation. */
    // "importHelpers": true,                            /* Allow importing helper functions from tslib once per project, instead of including them per-file. */
    // "importsNotUsedAsValues": "remove",               /* Specify emit/checking behavior for imports that are only used for types. */
    // "downlevelIteration": true,                       /* Emit more compliant, but verbose and less performant JavaScript for iteration. */
    // "sourceRoot": "",                                 /* Specify the root path for debuggers to find the reference source code. */
    // "mapRoot": "",                                    /* Specify the location where debugger should locate map files instead of generated locations. */
    // "inlineSources": true,                            /* Include source code in the sourcemaps inside the emitted JavaScript. */
    // "emitBOM": true,                                  /* Emit a UTF-8 Byte Order Mark (BOM) in the beginning of output files. */
    // "newLine": "crlf",                                /* Set the newline character for emitting files. */
    // "stripInternal": true,                            /* Disable emitting declarations that have '@internal' in their JSDoc comments. */
    // "noEmitHelpers": true,                            /* Disable generating custom helper functions like '__extends' in compiled output. */
    // "noEmitOnError": true,                            /* Disable emitting files if any type checking errors are reported. */
    // "preserveConstEnums": true,                       /* Disable erasing 'const enum' declarations in generated code. */
    // "declarationDir": "./",                           /* Specify the output directory for generated declaration files. */
    // "preserveValueImports": true,                     /* Preserve unused imported values in the JavaScript output that would otherwise be removed. */

    /* Interop Constraints */
    // "isolatedModules": true,                          /* Ensure that each file can be safely transpiled without relying on other imports. */
    // "verbatimModuleSyntax": true,                     /* Do not transform or elide any imports or exports not marked as type-only, ensuring they are written in the output file's format based on the 'module' setting. */
    // "allowSyntheticDefaultImports": true,             /* Allow 'import x from y' when a module doesn't have a default export. */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules. This enables 'allowSyntheticDefaultImports' for type compatibility. */
    // "preserveSymlinks": true,                         /* Disable resolving symlinks to their realpath. This correlates to the same flag in node. */
    "forceConsistentCasingInFileNames": true,            /* Ensure that casing is correct in imports. */

    /* Type Checking */
    "strict": true,                                      /* Enable all strict type-checking options. */
    // "noImplicitAny": true,                            /* Enable error reporting for expressions and declarations with an implied 'any' type. */
    "strictNullChecks": true,                         /* When type checking, take into account 'null' and 'undefined'. */
    // "strictFunctionTypes": true,                      /* When assigning functions, check to ensure parameters and the return values are subtype-compatible. */
    // "strictBindCallApply": true,                      /* Check that the arguments for 'bind', 'call', and 'apply' methods match the original function. */
    // "strictPropertyInitialization": true,             /* Check for class properties that are declared but not set in the constructor. */
    // "noImplicitThis": true,                           /* Enable error reporting when 'this' is given the type 'any'. */
    // "useUnknownInCatchVariables": true,               /* Default catch clause variables as 'unknown' instead of 'any'. */
    // "alwaysStrict": true,                             /* Ensure 'use strict' is always emitted. */
    // "noUnusedLocals": true,                           /* Enable error reporting when local variables aren't read. */
    // "noUnusedParameters": true,                       /* Raise an error when a function parameter isn't read. */
    // "exactOptionalPropertyTypes": true,               /* Interpret optional property types as written, rather than adding 'undefined'. */
    // "noImplicitReturns": true,                        /* Enable error reporting for codepaths that do not explicitly return in a function. */
    // "noFallthroughCasesInSwitch": true,               /* Enable error reporting for fallthrough cases in switch statements. */
    // "noUncheckedIndexedAccess": true,                 /* Add 'undefined' to a type when accessed using an index. */
    "noImplicitOverride": true,                       /* Ensure overriding members in derived classes are marked with an override modifier. */
    // "noPropertyAccessFromIndexSignature": true,       /* Enforces using indexed accessors for keys declared using an indexed type. */
    // "allowUnusedLabels": true,                        /* Disable error reporting for unused labels. */
    // "allowUnreachableCode": true,                     /* Disable error reporting for unreachable code. */

    /* Completeness */
    // "skipDefaultLibCheck": true,                      /* Skip type checking .d.ts files that are included with TypeScript. */
    "skipLibCheck": true                                 /* Skip type checking all .d.ts files. */
  },
  /* includeオプションの追加 */
  "include":[
    "./src/app/*.ts", 
    "./src/app/*.tsx",
    "./src/preload.ts"
  ]
}
```

#### tfconfig.json(※Electronの場合, レンダラープロセス用)
+ レンダラープロセスはESで作成する -> "module": "ES202X"
```
{
  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig to read more about this file */

    /* Projects */
    // "incremental": true,                              /* Save .tsbuildinfo files to allow for incremental compilation of projects. */
    // "composite": true,                                /* Enable constraints that allow a TypeScript project to be used with project references. */
    // "tsBuildInfoFile": "./.tsbuildinfo",              /* Specify the path to .tsbuildinfo incremental compilation file. */
    // "disableSourceOfProjectReferenceRedirect": true,  /* Disable preferring source files instead of declaration files when referencing composite projects. */
    // "disableSolutionSearching": true,                 /* Opt a project out of multi-project reference checking when editing. */
    // "disableReferencedProjectLoad": true,             /* Reduce the number of projects loaded automatically by TypeScript. */

    /* Language and Environment */
    "target": "ES2020",                                  /* Set the JavaScript language version for emitted JavaScript and include compatible library declarations. */
    "lib": ["dom", "dom.iterable", "esnext"],            /* Specify a set of bundled library declaration files that describe the target runtime environment. */
    "jsx": "react-jsx",                                  /* Specify what JSX code is generated. */
    // "experimentalDecorators": true,                   /* Enable experimental support for legacy experimental decorators. */
    // "emitDecoratorMetadata": true,                    /* Emit design-type metadata for decorated declarations in source files. */
    // "jsxFactory": "",                                 /* Specify the JSX factory function used when targeting React JSX emit, e.g. 'React.createElement' or 'h'. */
    // "jsxFragmentFactory": "",                         /* Specify the JSX Fragment reference used for fragments when targeting React JSX emit e.g. 'React.Fragment' or 'Fragment'. */
    // "jsxImportSource": "",                            /* Specify module specifier used to import the JSX factory functions when using 'jsx: react-jsx*'. */
    // "reactNamespace": "",                             /* Specify the object invoked for 'createElement'. This only applies when targeting 'react' JSX emit. */
    // "noLib": true,                                    /* Disable including any library files, including the default lib.d.ts. */
    // "useDefineForClassFields": true,                  /* Emit ECMAScript-standard-compliant class fields. */
    // "moduleDetection": "auto",                        /* Control what method is used to detect module-format JS files. */

    /* Modules */
    "module": "ES2020",                                /* Specify what module code is generated. */
    "rootDir": "./src",                                  /* Specify the root folder within your source files. */
    "moduleResolution": "node10",                        /* Specify how TypeScript looks up a file from a given module specifier. */
    // "baseUrl": "./",                                  /* Specify the base directory to resolve non-relative module names. */
    // "paths": {},                                      /* Specify a set of entries that re-map imports to additional lookup locations. */
    // "rootDirs": [],                                   /* Allow multiple folders to be treated as one when resolving modules. */
    // "typeRoots": [],                                  /* Specify multiple folders that act like './node_modules/@types'. */
    // "types": [],                                      /* Specify type package names to be included without being referenced in a source file. */
    // "allowUmdGlobalAccess": true,                     /* Allow accessing UMD globals from modules. */
    // "moduleSuffixes": [],                             /* List of file name suffixes to search when resolving a module. */
    // "allowImportingTsExtensions": true,               /* Allow imports to include TypeScript file extensions. Requires '--moduleResolution bundler' and either '--noEmit' or '--emitDeclarationOnly' to be set. */
    // "resolvePackageJsonExports": true,                /* Use the package.json 'exports' field when resolving package imports. */
    // "resolvePackageJsonImports": true,                /* Use the package.json 'imports' field when resolving imports. */
    // "customConditions": [],                           /* Conditions to set in addition to the resolver-specific defaults when resolving imports. */
    // "resolveJsonModule": true,                        /* Enable importing .json files. */
    // "allowArbitraryExtensions": true,                 /* Enable importing files with any extension, provided a declaration file is present. */
    // "noResolve": true,                                /* Disallow 'import's, 'require's or '<reference>'s from expanding the number of files TypeScript should add to a project. */

    /* JavaScript Support */
    "allowJs": true,                                  /* Allow JavaScript files to be a part of your program. Use the 'checkJS' option to get errors from these files. */
    // "checkJs": true,                                  /* Enable error reporting in type-checked JavaScript files. */
    // "maxNodeModuleJsDepth": 1,                        /* Specify the maximum folder depth used for checking JavaScript files from 'node_modules'. Only applicable with 'allowJs'. */

    /* Emit */
    // "declaration": true,                              /* Generate .d.ts files from TypeScript and JavaScript files in your project. */
    // "declarationMap": true,                           /* Create sourcemaps for d.ts files. */
    // "emitDeclarationOnly": true,                      /* Only output d.ts files and not JavaScript files. */
    "sourceMap": true,                                /* Create source map files for emitted JavaScript files. */
    // "inlineSourceMap": true,                          /* Include sourcemap files inside the emitted JavaScript. */
    // "outFile": "./",                                  /* Specify a file that bundles all outputs into one JavaScript file. If 'declaration' is true, also designates a file that bundles all .d.ts output. */
    "outDir": "./dst",                                   /* Specify an output folder for all emitted files. */
    // "removeComments": true,                           /* Disable emitting comments. */
    // "noEmit": true,                                   /* Disable emitting files from a compilation. */
    // "importHelpers": true,                            /* Allow importing helper functions from tslib once per project, instead of including them per-file. */
    // "importsNotUsedAsValues": "remove",               /* Specify emit/checking behavior for imports that are only used for types. */
    // "downlevelIteration": true,                       /* Emit more compliant, but verbose and less performant JavaScript for iteration. */
    // "sourceRoot": "",                                 /* Specify the root path for debuggers to find the reference source code. */
    // "mapRoot": "",                                    /* Specify the location where debugger should locate map files instead of generated locations. */
    // "inlineSources": true,                            /* Include source code in the sourcemaps inside the emitted JavaScript. */
    // "emitBOM": true,                                  /* Emit a UTF-8 Byte Order Mark (BOM) in the beginning of output files. */
    // "newLine": "crlf",                                /* Set the newline character for emitting files. */
    // "stripInternal": true,                            /* Disable emitting declarations that have '@internal' in their JSDoc comments. */
    // "noEmitHelpers": true,                            /* Disable generating custom helper functions like '__extends' in compiled output. */
    // "noEmitOnError": true,                            /* Disable emitting files if any type checking errors are reported. */
    // "preserveConstEnums": true,                       /* Disable erasing 'const enum' declarations in generated code. */
    // "declarationDir": "./",                           /* Specify the output directory for generated declaration files. */
    // "preserveValueImports": true,                     /* Preserve unused imported values in the JavaScript output that would otherwise be removed. */

    /* Interop Constraints */
    // "isolatedModules": true,                          /* Ensure that each file can be safely transpiled without relying on other imports. */
    // "verbatimModuleSyntax": true,                     /* Do not transform or elide any imports or exports not marked as type-only, ensuring they are written in the output file's format based on the 'module' setting. */
    // "allowSyntheticDefaultImports": true,             /* Allow 'import x from y' when a module doesn't have a default export. */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules. This enables 'allowSyntheticDefaultImports' for type compatibility. */
    // "preserveSymlinks": true,                         /* Disable resolving symlinks to their realpath. This correlates to the same flag in node. */
    "forceConsistentCasingInFileNames": true,            /* Ensure that casing is correct in imports. */

    /* Type Checking */
    "strict": true,                                      /* Enable all strict type-checking options. */
    // "noImplicitAny": true,                            /* Enable error reporting for expressions and declarations with an implied 'any' type. */
    "strictNullChecks": true,                         /* When type checking, take into account 'null' and 'undefined'. */
    // "strictFunctionTypes": true,                      /* When assigning functions, check to ensure parameters and the return values are subtype-compatible. */
    // "strictBindCallApply": true,                      /* Check that the arguments for 'bind', 'call', and 'apply' methods match the original function. */
    // "strictPropertyInitialization": true,             /* Check for class properties that are declared but not set in the constructor. */
    // "noImplicitThis": true,                           /* Enable error reporting when 'this' is given the type 'any'. */
    // "useUnknownInCatchVariables": true,               /* Default catch clause variables as 'unknown' instead of 'any'. */
    // "alwaysStrict": true,                             /* Ensure 'use strict' is always emitted. */
    // "noUnusedLocals": true,                           /* Enable error reporting when local variables aren't read. */
    // "noUnusedParameters": true,                       /* Raise an error when a function parameter isn't read. */
    // "exactOptionalPropertyTypes": true,               /* Interpret optional property types as written, rather than adding 'undefined'. */
    // "noImplicitReturns": true,                        /* Enable error reporting for codepaths that do not explicitly return in a function. */
    // "noFallthroughCasesInSwitch": true,               /* Enable error reporting for fallthrough cases in switch statements. */
    // "noUncheckedIndexedAccess": true,                 /* Add 'undefined' to a type when accessed using an index. */
    // "noImplicitOverride": true,                       /* Ensure overriding members in derived classes are marked with an override modifier. */
    // "noPropertyAccessFromIndexSignature": true,       /* Enforces using indexed accessors for keys declared using an indexed type. */
    // "allowUnusedLabels": true,                        /* Disable error reporting for unused labels. */
    // "allowUnreachableCode": true,                     /* Disable error reporting for unreachable code. */

    /* Completeness */
    // "skipDefaultLibCheck": true,                      /* Skip type checking .d.ts files that are included with TypeScript. */
    "skipLibCheck": true                                 /* Skip type checking all .d.ts files. */
  },
  /* includeオプションの追加 */
  "include":[
    "./src/render/**/*.ts", 
    "./src/render/**/*.tsx" ,
    "./src/preload.ts"
  ]
}
```

### Webpackの設定(webpack.config.js) @ Electron
```
// Reactの変換設定
const path = require('path');
const webpack = require('webpack');

// 変換対象から除外するモジュール(Electron)
const externalPlugins = new webpack.ExternalsPlugin('commonjs', [
    'app',
    'auto-updater',
    'browser-window',
    'content-traicing',
    'dialog',
    'electron',
    'gloal-shortcut',
    'ipc',
    'menu',
    'menu-item',
    'power-monitor',
    'protocol',
    'tray',
    'remote',
    'web-frame',
    'clipboard',
    'crash_reporter',
    'screen',
    'shell'
]);


module.exports = {
  // モード値を production に設定すると最適化された状態で、
  // development に設定するとソースマップ有効でJSファイルが出力される
  mode: 'development', // "production" | "development" | "none"

  devtool: "source-map", // *.js.mapが出力される

  // バンドルする粒度を制御
  entry: {
      clipboard_bundle: path.join(__dirname, 'dst', 'renderer', 'index_clipboard.js'),
  },

  output: {
      path: path.join(__dirname, "public", "static", "js"),
      filename: '[name].js'
    },

  module: {
    rules: [
      // JSの場合
      {
        test: /\.js[x]?$/, 
        use: 'babel-loader',
        exclude: [
          /node_modules/, 
          /src\//,
          /dst\//
        ]
      },
      // TSの場合
      {
        test: /\.ts[x]?$/,
        use: 'ts-loader',
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      },
      // CSSの場合
      {
        test: /\.css$/,
        use: [
          'style-loader',
          'css-loader'
        ],
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      },
      // SASSの場合
      {
        test: /\.sass$/,
        use: [
          'style-loader',
          'css-loader',
          'sass-loader'
        ],
        exclude: [
          /node_modules/,
          /src\//,
          /dst\//
        ],
      }
    ]
  },

  target: 'node',

    resolve: {
        extensions: [".js", ".jsx"]
    },

    plugins: [
      externalPlugins
    ]
}
```



### preload.js (メインプロセスとレンダラープロセスのブリッジ)
+ セキュリティを向上させる(インターネットに公開されるレンダラープロセスからメインプロセス(OSを弄る側)へのアクセスを制限する)
+ 必ず `nodeIntegration: false` にする
+ フロントエンドのwindowのプロパティオブジェクトと同じ機能を果たすオブジェクトを`electron`としてpreload.tsで定義する.
+ レンダラープロセス側とメインプロセス側の通信は必ず`electron`オブジェクトを介して行う.
```
// eslint-disable-next-line
const { contextBridge } = require('electron');
const { ipcRenderer } = require('electron');
const { clipboard } = require('electron');

// メインプロセス側のAPI(Node.js; e.g. require etc..)をレンダラープロセス側に公開する
// (セキュリティUP; nodeIntegration: false)
contextBridge.exposeInMainWorld('electron', {
    // Rendererプロセス側は, window.electronプロパティで公開したオブジェクトを参照できる.
    display: "API Electron!",
    ipcRenderer: ipcRenderer,
    getClipboardText: () => ipcRenderer.invoke('get-clipboard-text'),
    setClipboardText: (text: string) => ipcRenderer.invoke('set-clipboard-text', text),

    writeFile: (data: any): void => ipcRenderer.send('writeFile', data),
});
```

### メインプロセス側プログラム(main_clipboard.ts)
```
// const electron = require('electron');
import { app, BrowserWindow, ipcMain, clipboard } from 'electron';
import * as path from 'path';
import { writeFileSync } from 'fs';

/* レンダラープロセスに公開するAPI */
// on = handle at Main
// send = invoke at Renderer

// Main -> Renderer
ipcMain.handle('get-clipboard-text', (event) => {
    const clipboardText = clipboard.readText();
    return clipboardText;
});

// Main <- Renderer
ipcMain.handle('set-clipboard-text', (event, text) => {
    clipboard.writeText(text);
});

// Main <- Renderer
ipcMain.on('writeFile', (event, data) => {
    const jsonStr = JSON.stringify(data, null, 4);
    writeFileSync(path.join(app.getPath('userData')), jsonStr, 'utf8');
});


app.on('ready', createWindow);

function createWindow(): void {

    // Top-Level ウィンドウ
    let win = new BrowserWindow({
        width: 1024,
        height: 768,
        webPreferences: {
            nodeIntegration: false,
            contextIsolation: true,
            preload: path.join(__dirname, "..", "preload.js")
        }
    });

    // console.log(`[Check __dirname] ${__dirname}`);
    const pathname: string = path.join(__dirname, "..", "..", "html", "clipboard_index.html");
    // console.log(`[Check pathname] ${pathname}`);

    // ローカルファイル
    win.loadFile(pathname);

    /* レンダラープロセスのためのデバッグツール設定 */
    win.webContents.openDevTools();

    // htmlをロードしてから画面表示させる
    win.on('ready-to-show', () => {
        win.show();
    });

    win.on('show', () => {
        console.log('show browser-window.');
    });

    // コールバック
    const fn = (event: any) => {
        console.log('[Callback] focus: ' + event.sender/*.id*/);
    }

    
} // function createWindow(): void

// app.whenReady().then(createWindow); // 非同期


/* イベント */

// 起動処理の完了
app.on('will-finish-launching', () => {
    /* windowsではここに初期化処理を記述する */
    // macOSのCOCOAフレームワークにあるapplicationWillFinishLaunchingイベントに相当する
    console.log('[Event] will-finish-launching');
});

// 初期化処理終了(macOS)
// app.on('ready', () => {
//     /* macOSではこちらに初期化処理を記述する */
//     console.log('[Event] ready');
// });


// ウィンドウがフォーカスされた
app.on('browser-window-focus', (event: any) => {
    console.log('[Event] browser-window-focus; Forcacing window with ' + event.sender/*.id*/);
});

// ウィンドウのフォーカスが外れた
app.on('browser-window-blur', (event: any) => {
    console.log('[Event] browser-window-blur; Unforcasing widnow with ' + event.sender/*.id*/);
});

// event.sender: イベントが発生したウィンドウ
// evnet.sender.id: イベントが発生したウィンドウのID(Unique)

// BrowserWindowが生成された
app.on('browser-window-created', (event: any) => {
    console.log('[Event] browser-window-created: ' + event.sender/*undefined*/);
});

// Webコンテンツが生成された
app.on('web-contents-created', (event: any) => {
    console.log('[Event] web-contents-created: ' + event.sender/*undefined*/);
});

// 全ウィンドウ削除時
app.on('window-all-closed', () => {
    console.log("[Event] window-all-closed; Electron has closed all windows.");
    if (process.platform == 'darwin') {
        app.quit();
    }
});

// Windowsの場合, すべてのウィンドウを閉じ始める前に呼ばれる
app.on('before-quit', () => {
    // macOSの場合アプリを落とす直前に呼ばれる.
    console.log("[Event] before-quit; Electron is going to remove all windows.");
});

// Windowsの場合, 終了する直前に呼ばれる
app.on('will-quit', () => {
    // macOSの場合アプリを落とす直前に呼ばれる.
    console.log("[Event] will-quit; Electron is quiting...");
});

// 終了時に呼ばれる
app.on('quit', () => {
    console.log("[Event] quit; Electron has quited (terminated).");
});
```

### レンダラープロセス側プログラム(index_clipboard.ts)
```
import React from 'react';
import ReactDOM from 'react-dom';

// レンダラープロセスのコンテキストにあるスクリプトは, CommonJS(Node.js)のrequireを使えない.
// TSコンパイルで内部的にCommpnJSのrequireが呼び出されるので注意. 
// 基本、レンダラープロセスのコンテキスト(Webフロントエンド)ではCommonJSの文脈を使わない.
// const electron = require('electron');
// const clipboard = electron.clipboard;
// import { clipboard } from "electron";

// Eelectronでは, preload.js内にcontextBridge.exposeInMainWorldメソッドで,
// メインプロセス側のメソッドをブラウザのwindow.*を通して使用する。
// https://chiilabo.com/2021-12/electron-require-error-process-script-context/
console.log('[Check window.electron]');
console.log(window.electron);
console.log('[End]');

type ClipboardState = {
    text: string;
    isActive: boolean;
    zen2han: boolean;
};

class ClipboardApp extends React.Component {
    state: ClipboardState;

    constructor(props: Readonly<{}>) {
        super(props);
        this.state = {
            text: "ＡＢＣこんにちはHelloWorldＸＹＺ",
            isFirst: false,
            isActive: false,
            zen2han: true,
        };

        // クリップボード監視用タイマーをセット
        setInterval((e: any): void => this.tick(), 1000);
    }

    // 全角英数を半角英数に変換する
    convToHalfWidth(str: string): string {
        const s2: string = str.replace(/[Ａ-Ｚａ-ｚ０-９]/g, (s: string) => {
            return String.fromCharCode(s.charCodeAt(0) - 0xFEE0);
        });
        return s2;
    }

    async tick(): void {
        if (!this.state.isActive) {
            return;
        }

        let text: string;
        let flag: boolean = this.state.isFirst;
        if (!flag) {
            text = this.state.text;
            flag = true;
        } else {
            text = await window.electron.getClipboardText();
        }
        // text = this.state.text;
        
        let clip: string;
        if (this.state.zen2han) {
            clip = this.convToHalfWidth(text);
        }
        if (clip !== text) {
            await window.electron.setClipboardText(clip);
        }

        // 再描画
        this.setState({
            text: clip,
            isFirst: flag
        });
    }

    changeState(e: React.ChangeEvent<HTMLInputElement>): void {
        const name: string = e.target.name;
        // 再描画
        this.setState({
            [name]: !this.state[name]
        });
    }

    // クリップボードの入力再描画用
    doChange(e: React.ChangeEvent<HTMLInputElement>): void {
        const clipboardText: string = e.target.value;
        // 再描画
        this.setState({
            text: clipboardText
        });
    }

    render(): React.ReactNode {
        const taStyle: {} ={
            width: '100%',
            height: '300px',
            backgroundColor: '#F4F4F4'
        };

        return (
            <div className='window'>
                <div className='window-content'>
                    <div className='pane-group'>
                        <div className='pane-sm sidebar'>
                            <div>
                                <ul className='list-group'>
                                    <li className='list-group-item'>
                                        <label>
                                            <input type='checkbox'
                                                checked={this.state.isActive}
                                                name='isActive'
                                                onChange={e => this.changeState(e)}
                                            />
                                            監視を有効
                                        </label>
                                    </li>
                                    <li className='list-group-item'>
                                        <label>
                                            <input type='checkbox'
                                                checked={this.state.zen2han}
                                                name='zen2han'
                                                onChange={e => this.changeState(e)}
                                            />
                                            全角英数を半角英数にする
                                        </label>
                                    </li>
                                </ul>
                            </div>
                        </div>
                        <div className='pane'>
                            <div className='padded-more'>
                                クリップボード:<br />
                                <textarea style={taStyle} 
                                    value={this.state.text}
                                    onChange={e => this.doChange(e)} />
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        );
    }
}

// React < 17.x
ReactDOM.render(<ClipboardApp />, document.getElementById('root'));

// Recomend : React > 18.x
// const root = ReactDOM.createRoot(
//     document.getElementById('root') as HTMLElement
// );
// root.render(<ClipboardApp />);
```