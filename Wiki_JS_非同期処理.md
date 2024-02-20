# 非同期処理の基礎

## 参考

+ JavaScript 非同期処理 https://jsprimer.net/basic/async/
+ JavaScript Promise https://azu.github.io/promises-book/

## Javascriptの非同期処理の実現方法
+ JavaScriptはシングルスレッドのイベントループが基盤
+ イベントループのタスクキューには, 複数のタスクキューと一つのマイクロタスクキューの2種類がある.
+ イベントループでは, 複数のタスクキューから一つ選び, タスクを一つ実行する. その後, マイクロタスクキューのマイクロタスクをすべて実行する
+ JavaScriptでワーカースレッドを使用する場合は, 別途, `Web Worker`APIを使用する. こちらは, 並列処理になる.
+ UI処理はメインスレッドで行われる
+ 非同期処理もメインスレッドで行われる(Delayによる遅延実行). つまり, 並行処理.
+ 同期処理と非同期処理はメインスレッド上での並行処理(コンテキストスイッチ)によって実現される.
+ 非同期処理実行直後に,重い同期処理を行うとその分非同期処理も遅延する.

## JavaScriptの非同期処理関連のサポート
+ コールバック関数&API(setTimeout関数等)
+ コールバック関数&XHR(XMLHttpRequest)
+ Promiseオブジェクト
+ Async/Await構文

## APIによる非同期処理

### 非同期APIの種類
+ Browser API (Web API)・・・setTimeout関数など
+ Runtime API (Node, Deno)・・・readFile関数など

### タスクベースとマイクロタスクベース

#### タスクベース
+ コールバック関数をタスクAPIに注入する. e.g. setTimeout, setInterval

#### マイクロタスクベース
1. コールバック関数をマイクロタスクAPIに注入する. e.g. queueMicrotask, MutationObserver
2. Promiseベース・・・Promiseを返す関数(fetch, Blob.textなど), Async/Await構文

#### 実行タイミング
+ タスクベースとマイクロタスクベースでは実行タイミングや考え方が異なる.
+ 非同期APIは実質的にスレッドとして機能するので, その内部について知らなければマルチスレッドでの並列処理な状態が発生しているように見かけ上見える.
+ 各非同期APIは様々なメカニズムを抽象化して非同期処理を実現しているため, 並行になる言えても並列になるとは言い切れない(APIの実装次第). e.g. setTimeout関数は並行処理.

##### 並行と並列
+ 並行∧~並列 = JS
+ 並行∧並列 = OSのカーネル
+ ~並行∧並列 = タスクをマルチスレッドで分散処理する
+ ~並行∧~並列 = シングルスレッドで一つのタスクを実行する


### setTimeout関数のコールバックによる非同期処理
```
function taskA() {
  console.log("タスクA実行 at " + Date.now());
}

function taskB() {
  console.log("タスクB実行 at " + Date.now());
}

function taskAsync() {
  console.log("非同期タスク実行 at " + Date.now());
}

taskA();

setTimeout(() => {
  taskAsync();
}, 1000); // 1秒後に実行

taskB();
```

+ タスクフロー
```
メインスレッドでの非同期処理の流れ
--------------------------------------------------------->
[タスクA] [非同期タスクを登録] [タスクB] [非同期タスク]
```

### 重い同期処理が非同期処理の実行を遅延させる
```
// 指定した`timeout`ミリ秒経過するまで同期的にブロックする関数
function blockTime(timeout) {
  const startTime = Date.now();
  while (true) {
    const diffTime = Date.now() - startTime;
    if (diffTime >= timeout) {
      return;
    }
}

const startTime = Date.now();
taskA();

// 10ミリ秒後にコールバック関数を呼び出すようにタイマーに登録
setTimeout(() => {
  const endTime = Date.now();
  taskAsync();
  console.log('非同期処理のコールバックがよばれました');
}, 10); // 10ms

blockTime(1000); // 1秒ブロック
taskB();
```

+ タスクフロー
```
メインスレッドでの非同期処理の流れ
------------------------------------------------------------------------------>
[タスクA] [非同期タスクを登録] [同期的にブロックする処理(1sec)] [タスクB] [非同期タスク(遅延)]
```



## XHRによる非同期処理
+ Async/AwaitやPromise以前に使われていたビルドインオブジェクト.
+ XMLHttpRequestオブジェクトを生成して, コールバック関数を登録する.
```
const xhr = new XMLHttpRequest();
xhr.open("GET", url, /*非同期*/true[,/*同期*/false);

// 成功時のコールバック関数を登録
xhr.onload = () => { // statement };

// 失敗時のコールバック関数を登録
xhr.onerror = () => { // statement };

// Httpリクエストを送信
xhr.send(/*body*/);
```



## Promise
+ 非同期処理の状態や結果を表現するビルドインオブジェクト.
+ 3つの内部状態: Pending状態, Fulfilled状態, Rejected状態 を持つ(Settled状態: Fulfill状態 or Reject状態)
+ 外部から内部状態にアクセスする方法はない.
+ 一度でもFulfilled状態またはRejected状態になるとそれ以降状態変化は起きない(Settled状態)
+ Executorオブジェクト(resolveコールバック関数とrejectコールバック関数を引数に取る)を登録できる.
+ ExecutorオブジェクトでFulfill状態, Reject状態になる前の共通処理を注入できる.
+ thenメソッドで状態が確定した際のコールバック関数の定義を行う.
+ Promiseオブジェクトを戻り値とする関数を連結することでPormiseチェイン記法による簡潔な記述が可能.

### Promiseインスタンスの作成
+ 必ずnew演算子でPromiseインスタンスを生成する
+ executor関数`(resolve,reject) => {}`の中で非同期処理を行う.
```
type Executor = (resolve: (value: any) => void, reject: (reason: any) => void) => void;

const executor: Executor = (resolve, reject) => {
    // 非同期処理

    // 注入したい共通処理

    // 成功 -> resolveを呼ぶ
    resolve(...);

    // 失敗 -> rejectを呼ぶ
    reject(....);
};

const promise = new Promise(executor);

// 成功時のコールバック関数
const onFulfilled = () => {
    console.log("resolveされたときに呼ばれる");
};

// 失敗時のコールバック関数
const onRejected = () => {
    console.log("rejectされたときに呼ばれる");
};

// thenメソッドでコールバックを設定
promise.then(onFulfilled, onRejected);
```

#### 具体例

```
// 1000ミリ秒未満のランダムなタイミングでレスポンスを擬似的にデータ取得する関数
// 指定した`path`にデータがある場合, 成功として**Resolve**状態のPromiseインスタンスを返す.
// 指定した`path`にデータがない場合, 失敗として**Reject**状態のPromiseインスタンスを返す.

function dummyFetch(path) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (path.startsWith("/success")) {
                resolve({ body: `Response body of ${path}` })
            } else {
                reject(new Error("Not found"));
            }
        }, 1000 * Math.random());
    });
}

// success/data リソースが存在するので, onFulFilledコールバック関数を実行する
// /success/data のリソースが存在するので成功してonFulFilledが呼ばれる.
dummyFetch("/success/data").then(function onFulFilled(response) {
    console.log(response);
}, function onRejected(error) {
    // この行は実行されない
});

// failure/data リソースは存在しないので, onRejectedコールバック関数を実行する
dummyFetch("failure/data").then(function onFulFilled(response) {
  // この行は実行されない
}, function onRejected(error) {
    console.error(error); // Error: "Not found"
});
```

### 上記の記述はめんどくさいので、通常下記の省略形を使う

```
// asyncPromiseTask関数は, Promiseインスタンスを返す
function asyncPromiseTask() {
    // ここまでは同期的に処理される
    return new Promise((resolve, reject) => {
        // 共通で行いたい処理をここに注入
        // 非同期処理に成功した場合 -> resolveコールバック関数を呼ぶ
        // 非同期処理に失敗した場合 -> rejectコールバック関数を呼ぶ
    });
}

// asyncPromiseTask関数の非同期処理が成功したとき
asyncPromiseTask().then(() => {
  // 成功時のコールバック処理
}).catch(() => {
  // 失敗時のコールバック処理
});
```


### 失敗時のコールバック関数のみを登録する方法
+ 実用性はない
+ then(undefined, onRejected)でプロミスにコールバック関数を登録する
+ then(undefined, onRejected)は理解しずらいので, catch(onRejected)を使用すべし.(推奨)
```
function errorPromise(message) {
    return new Promise((resolve, reject) => {
        reject(new Error(message));
    });
}

// 非推奨
errorPromise("thenでエラーハンドリング").then(undefined, (error) => {
    console.log(error.message); // thenでエラーハンドリング
});

// 推奨
errorPromise("catchでエラーハンドリング").catch(error => {
    console.log(error.message); // catchでエラーハンドリング
});
```

#### Fulfilled状態となっているPromiseインスタンスの作成
+ `Promise.resolve()`でインスタンス化可能
+ `Promise.resolve()`はシンタックスシュガー. 下記と同じ
```
const fulfilledPromise = new Promise((resolve, reject) => {
    resolve();
});
```

+ resolveに実引数を渡すことが可能
```
const fulfilledPromise = Promise.resolve(33);
fulfilledPromise.then(value => console.log(value); // 33 });
```

#### Rejected状態となっているPromiseインスタンスの作成
+ `Promise.reject()`でインスタンス化可能
+ `Promise.reject()`はシンタックスシュガー. 下記と同じ
```
const rejectedPromise = new Promise((resolve, reject) => {
    reject(new Error("エラー"));
});

rejectedPromise.catch(() => {
    console.log("Invoke callback func");
});
```

+ 実引数を渡すことが可能
```
Promise.reject(new Error("エラー")).catch(() => {
    console.log("2. コールバック関数が実行されました.");
});
console.log("1. 同期的な処理が実行されました.");
```



### PromiseとsetTimeoutによる非同期処理の遅延実行
+ delay関数は, resolveコールバック関数を遅延実行する.
+ 成功時のresolveコールバック関数のみを登録するパターン.

#### 具体例
```
function delay(timeoutMs) {
    // ここまでは, 同期処理
    // 失敗時のrejectコールバックは登録しない.
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve();
        }, timeoutMs);
    });
}

// thenメソッドで指定したコールバック関数を遅延実行できる
delay(10/*ms*/).then(() => {
    console.log("10ミリ秒後に呼ばれる");
});
```

#### Promiseは一度状態が決まると状態が固定される
```
const promise = new Promise((resolve, reject) => {
    // 非同期でresolveする
    setTimeout(() => {
        resolve(); // Fulfilled状態となる.
        resolve(); // Settled状態のため, 2度目のresolveはスキップされる.
        reject(new Error("エラー")); // Settled状態のため, 失敗のrejectの実行はスキップされる.
    }, 16/*ms*/);
});

promise.then(() => {
    console.log("Fulfilled状態となった");
}, (error) => {
    // この行は実行されない
});
```


### Promiseチェーン
+ 非同期処理が終わったら次の(複数の)非同期処理を順番に呼びたいシーンで使用する.
+ 実現方法は, `then`や`catch`が新たなPromiseインスタンスを生成して関数の戻り値として返すことで可能.
+ C++の`std::ostream& operator<<(std::ostream& os, type value)`と同じ考え方.

#### Promiseチェーンの基本
```
Promise.resolve()
    .then(() => {
        // thenメソッドは新しいPromiseインスタンスを生成して戻り値にする
        console.log(1);
    })
    .then(() => {
        console.log(2);
    });
```

+ Promiseチェーンは下記と同じ結果になる
```
// Promiseチェーンを変数に入れた場合
const firstPromise = Promise.resolve();
const secondPromise = firstPromise.then(() => {
    console.log(1);
});
const thirdPromise = secondPromise.then(() => {
    console.log(2);
});

// それぞれ新しいPromiseインスタンスが生成される
console.log(firstPromise === secondPromise); // false
console.log(secondPromise === thirdPromise); // false
```

##### 具体例1
```
// asyncTask関数はPromiseインスタンスを返す
function asyncTask() {
    return Math.random() > 0.5 
        ? Promise.resolve("成功")
        : Promise.reject(new Error("失敗"));
}

asyncTask()
    // thenメソッドは新しいPromiseインスタンスを返す
    .then(function onFilfulled(value) {
        console.log(value); // 成功
    }
    // catchメソッドは新しいPromiseインスタンスを返す
    .catch(function onRejected(error) {
        console.log(error.message); // 失敗
    });
```
+ PromiseがRejected状態となった場合, 最も近いcatchメソッドが呼ばれる.
+ 上記の場合, thenメソッドは呼ばれない.

##### 具体例2
+ Rejected状態のPromiseインスタンスに対して, then -> then -> catch でPromiseチェーンを実行する
+ 2つのthenメソッドはスキップされる

```
// Rejected状態のPromiseは, 次の失敗時の処理までスキップする
const relectedPromise = Promise.reject(new Error("失敗"));
rejectedPromise.then(() => {
    // このthenコールバック関数はスキップ
}). then(() => {
    // このthenコールバック関数はスキップ
}).catch(error => {
    console.log(error.message); // 失敗
});
```

#### Promiseチェーンで値を返す
+ コールバック関数の戻り値を次のコールバック関数の実引数として渡すことができる.
```
Promise.resolve(1).then(value => {
    console.log(value); // 1
    return value * 2;
}).then((value) => {
    console.log(value); // 2
    return value * 2;
}).then(function (value) {
    console.log(value); // 4
    return value * 2;
}).then(function onFulfilled(value) {
    console.log(value); // 8
    return value * 2;
}).then(value => {
    console.log(value); // 16
    // 値を返さない場合は, undefinedを返す.
}).then(value => {
    console.log(value); // undefined
});
```

#### Promiseチェーンでcatchメソッドが返すPromiseインスタンスの状態はFulfilled状態なので注意
+ catchメソッド後のチェーンメソッドはthenメソッドが呼ばれる.
```
Promise.reject(new Error("エラー")).catch(error => {
    console.error(error); // Error: エラー
}).then(() => {
    console.log("thenのコールバック関数が呼ばれる");
});
```

#### コールバック関数でPromiseインスタンスを返す
+ Promiseチェーンでthen/catchが一度キャッチすると, Fulfilled状態なPromiseインスタンスで戻り値をラップして返すので, 次に呼ばれるチェーンメソッドは成功時(then)であった.
+ then/catchコールバックがPromiseインスタンスを戻り値にする場合, Promiseインスタンスの状態はFulfilled状態とは限らない. プログラマ側で状態を選択できる.

##### 具体例1
```
Promise.resolve().then(function onFulfilledA() {
    return Promise.reject(new Error("失敗"));
}).then(function onFulfilledB() { // return Rejected-Promise Instance
    // onFulfilledBは, 呼ばれない
}).catch(function onRejected(error) {
    console.log(error.message); // 失敗
}).then(function onFulfilledC() { // return Fulfilled-Promise Instance
    console.log("onFulfilledCは呼び出される");
});
```

##### 具体例2
```
function main() {
    return Promise.reject(new Error("エラー"));
}

// mainはRejectedなPromiseを返す
main().catch(error => {
    console.error(error); // Error: エラー
    
    // Promiseチェーンはそのまま, エラーを継続させる
    return Promise.reject(error);
}).then(() => {
    // 前のcatchでRejectedなPromiseが返されたため, スキップされる
}).catch(error => {
    console.log("メイン処理が失敗した");
});
```

### finally 
+ Promiseチェーンの最後に必ず処理を実行する
+ `try...catch...finally`構文と同じ
+ 非同期にリソース(ファイルディスクリプタ)などの取得に便利. 
+ e.g. `try { open(); ... read(); ... write(); ... close(); } catch (error) { ... }`

```
const promise = Math.random() < 0.5 ? Promise.resolve() : Promise.reject();
promise.then(() => {
    console.log("Promiseのthenメソッド");
}).catch((error) => {
    console.log("Promiseのcatchメソッド");
}).finally(() => {
    // 成功, 失敗のどちらの場合でも呼び出される
    console.log("Promise finally done");
});
```

#### 具体例
```
function dummyFetch(path) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (path.startsWith("/resource")) {
                resolve({ body: `Response body of ${path}` });
            } else {
                reject(new Error("Not found"));
            }
        }, 1000 * Math.random()); // [0, 1]s
    });
}

// リソースを取得中かどうかのフラグ
let isLoading = true;
dummyFetch("resource/A").then(response => {
    console.log(response);
}).catch(error => {
    console.error(error);
}).finally(() => {
    isLoading = false;
    console.log("Promiseのfinallyメソッド");
});
```

### Promiseチェーンで逐次処理
+ Promiseチェーンで非同期処理の流れを書く最大のメリットは, 非同期処理の様々なパターンに対応できること.
+ 典型的な例として複数の非同期処理を順番に処理していく逐次処理の例を示す.
+ 単純にthenメソッドで繋いでいくだけ.

```
// 非同期関数
function dummyFetch(path) {
    return new Promise((resolve, reject) => {
         setTimeout(() => {
             if (path.startsWith("/resource")) {
                 resolve({ body: `Response body of ${path}`);
             } else {
                 reject(new Error("Not found"));
             }
         }, 1000 * Math.random());
});

// 同期処理
const results = [];

// Resource Aを取得する
dummyFetch("/resource/A").then(response => {
    results.push(response.body);

    // Resource Bを取得する
    return dummyFetch("/resource/B");
}).then(response => {
    result.push(response.body);
}).then(() => {
    console.log(results); // ["Response body of /resource/A", "Response body of /resource/B"]
});
```

### Promise.all()で複数のPromiseをまとめる
+ 複数のPromiseを使った非同期処理を一つのPromiseとして扱うことができる.
+ Promise.all()は, Promiseインスタンスの配列を受け取り, 新しいPromiseインスタンスを返す.
+ 各Promise非同期処理が並列で実行される(順序の保証はない)
+ すべてのPromiseインスタンスがFulfilled状態となった場合, 返り値のPromiseインスタンスもFulfilled状態となる.
+ ひとつでもRejected状態となった場合, その時点で 返り値のPromiseインスタンスもRejected状態となる.
+ thenメソッドで登録したコールバック関数の実引数には, Promiseインスタンスの配列が入る. Promiseインスタンスの順序は, 定義時と同じ.

```
function delay(timeoutMs) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve(timeoutMs);
        }, timeoutMs);
    });
}

const promise1 = delay(1);
const promise2 = delay(2);
const promise3 = delay(3);

Promise.all([promise1, promise2, promise3]).then(function (values) {
    console.log(values); // [1,2,3]
    // 1は1ms後
    // 2は2ms後
    // 3は3ms後
    // Promise.all().then(callback)は, 少なくとも3ms後に非同期実行される.
});
```

#### 複数リソースをPromise.all()でまとめて取得する方法は, 並列処理のため逐次処理より高速にリソースにアクセスできる
```
// 非同期関数
function dummyFetch(path) {
    return new Promise((resolve, reject) => {
         setTimeout(() => {
             if (path.startsWith("/resource")) {
                 resolve({ body: `Response body of ${path}`);
             } else {
                 reject(new Error("Not found"));
             }
         }, 1000 * Math.random());
});

const fetchedPromise = Promise.all([
    dummyFetch("/resource/A"),
    dummyFetch("/resource/B")
]);

fetchPromise.then(([response1, responseB]) => {
    console.log(responseA.body); // Response body of /resource/A
    console.log(responseB.body); // Response body of /resource/B
});
```

+ 一つでもPromiseが失敗するとPromise.all()はRejected状態になるので, thenメソッドは実行されない.
```
// 非同期関数
function dummyFetch(path) {
    return new Promise((resolve, reject) => {
         setTimeout(() => {
             if (path.startsWith("/resource")) {
                 resolve({ body: `Response body of ${path}`);
             } else {
                 reject(new Error("Not found"));
             }
         }, 1000 * Math.random());
    });
}

const fetchedPromise = Promise.all([
    dummyFetch("/resource/A"),
    dummyFetch("/not_found/B")
]);

fetchPromise.then(([response1, responseB]) => {
    console.log(responseA.body); // Response body of /resource/A
    console.log(responseB.body); // Response body of /resource/B
}).catch(error => {
    console.error(error); // Error: Not found
});
```

### Promise.rase
+ Promise.all()は, 複数のPromiseが完了するまで待機する処理.
+ 文字通り複数のPromiseを競わせる.
+ Promise.rase()は, 一つでもPromiseが完了した場合, 処理を実行する.
+ Promiseインスタンスの配列を受け取り, 新しいPromiseインスタンスを返す.
+ 配列の中で一番最初にSettled状態になったPromiseと同じ状態となる.

```
function delay(timeoutMs) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve(timeoutMs);
        }, timeoutMs);
    });
}

const promise1 = delay(1);
const promise2 = delay(2);
const promise3 = delay(3);

Promise.rase([promise1, promise2, promise3]).then(function (value) {
    // 最も早く終了するPromiseはdelay(1) 1ms後のもの
    console.log(values); // 1
});
```

#### Promise.rase()で, 非同期処理のタイムアウトを実装できる
+ 基本的考え方 : timeout()関数のPromiseとタイムアウト対象のPromiseをraseで競わせる.
```
// `timeMs`ミリ秒後にrejectする非同期処理関数
function timeout(timeoutMs) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            reject(new Error(`Timeout: ${timeoutMs}ミリ秒経過`));
        }, timeoutMs);
    });
}

// タイムアウト対象の非同期処理(Promiseインスタンス)
function dummyFetch(path) {
    return new Promise((resolve, reject) => {
         setTimeout(() => {
             if (path.startsWith("/resource")) {
                 resolve({ body: `Response body of ${path}`);
             } else {
                 reject(new Error("Not found"));
             }
         }, 1000 * Math.random());
    });
}

// 500ミリ秒以内にリソースを取得できなければ, 失敗(Rejected状態)時の処理が呼ばれる.
Promise.rase([
    dummyFetch("/resource/data"),
    timeout(500),
]).then(response => {
    console.log(response.body); // Response body of /resource/data
}).catch(error => {
    console.log(error.message); // Timeout: 500ミリ秒経過
});
```

## Async/Await以外の非同期処理での例外処理

+ `try...catch`構文が使えない
```
try {
    setTimeout(() => {
        throw new Error("非同期なエラー");
    }, 10); // 10ms後に実行
} catch (error) {
    // 非同期エラーはキャッチできないため, この行はスキップされる.
}
console.log("この行は実行される");
```

+ 非同期エラーはコールバック関数内でキャッチしなければならない.
+ 非同期処理の外からは非同期処理の中で例外が発生したかわからない.
+ 非同期処理の外から非同期処理の中の例外の発生を知るためには, 非同期処理の外へ伝える方法が必要.

```
// 非同期処理の外
setTimeout(() => {
    // 非同期処理の中
    try {
        throw new Error("エラー");
    } catch (error) {
        console.log("非同期エラーをキャッチできる");
    }
}, 10); // 10ms後に事項
console.log("この行は実行される");
```

### Promiseと例外
+ Promiseコンストラクタ内部で例外が発生した場合, 自動的に例外がキャッチされる.
+ コンストラクタ内部で発生した例外は, Reject状態と見なされるので, 失敗時のエラーハンドリング(catch)で処理できる
```
// 故意にPromiseコンストラクタ内部で例外を発生させる関数
function throwPromise() {
    return new Promise((resolve, reject) => {
        // 故意に例外をスロー
        throw new Error("Promiseコンストラクタ内部の故意な例外");
    });
}

// catchで故意な例外をキャッチ
throwPromise().catch(error => {
    console.log(error.message); // Promiseコンストラクタ内部の故意な例外
}
```

### then/catchコールバック関数内部での例外発生とPromiseチェーン
+ thenやcatchメソッド内部でも例外が発生する.
+ 発生した例外はRejected状態なPromiseインスタンスでラッピングされて外に出力される.
+ Promiseチェーンを採用していた場合, 例外発生時に次に呼ばれるコールバックメソッド(then/catch)は, 最も近い失敗時の処理が呼び出される.
```
Promise.resolve.then(() => {
    // 故意に例外を発生させる -> thenメソッドはRejected状態のPromiseインスタンスを返す.
    throw new Error("例外");
}).then(() => {
    // このthenのコールバック関数は呼び出さない.(スキップされｒ)
}).catch(error => {
    console.log(error.message); // 例外
}); 
```


## Async/Await構文
+ async : Promise(Pending状態)な戻り値を返す関数を定義する.
+ await : Promiseの状態が確定して戻り値を参照できるまで待機する. awaitによる待機の影響はあくまでasync関数スコープ内のawaitキーワード以降のみ.
+ async関数も関数内スコープにawait式がない場合, 同期処理される.
+ プログラム全体は常にノンブロッキングで処理が走る.
+ JSは基本並行処理だがfetchAPI等で通信処理(OSのシステムコールが走る)が発生した場合, 実際に並列処理になっている可能性があるが, 1プロセスであるJSV8エンジンからは知るすべがない.
+ 大部分は待ち時間が重なった状態である. 

### 具体例1
```
const sendRequest = async () => {
  const url = "https://httpbin.org/delay/1";
  const res = await fetch(url);
  return res.status; // Promise<res.status/*number*/>
};
```

### 具体例2 (並行処理)
```
// 複数のfetchAPIの完了を待たずに呼び出す
async function retrieveResources() {
  fetch(url1);
  fetch(url2);
  fetch(url3);
  console.log("fetchの完了を待たずに実行される");
};
```

### 具体例3 (逐次処理)
```
// 一つずつfetchを完了して次の処理を実行する
async function retrieveResources() {
  await fetch(url1);
  await fetch(url2);
  await fetch(url3);
  console.log("すべてのfetchが完了して実行される");
};
```

### 具体例4
```
async function fetcher(url) {
  const res = await fetch(url);
  const text = await res.text(); // Content-Type: text/plain
  return text; // Promise<string>
};
```

### 具体例5
```
// 非同期にリソースにアクセスして高速化しつつ、安全に呼び出し元に処理を戻す
async function retrieveResources() {
  const manageFetcher = Promise.all([
    fetcher(url1), fetcher(url2), fetcher(url3)
  ]);
  
  manageFetcher.then((data: Array<{}>) => {
    console.table(data);
  });
};
```
