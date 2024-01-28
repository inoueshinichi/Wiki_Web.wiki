# JSのURLSearchParamsオブジェクトの使い方

## 参考
+

## 基本
```
const urlSearchParams = new URLSearchParams();
urlSearchParams.append('userid', '20240128');
urlSearchParams.append('passwd', 'password');
console.log('Number of query params', urlSearchParams.size);

const url = origin + '/' + urlSearchParams.toString();

// XHR or fetchAPI
...
```

## プロパティ
| プロパティ | 説明 |
| :-- | :-- |
| *.size | 検索パラメータ(クエリ)の数 |

## メソッド
| メソッド | 説明 |
| :-- | :-- |
| *.append(key, value) | 末尾にクエリ追加 |
| *.delete(key) | クエリ削除 |
| *.entries() | (key,value)形式でクエリの配列を取得 |
| *.forEach(...) | ループ処理 |
| *.get(key) | keyに該当する最初のvalueを取得 |
| *.getAll(key) | keyに該当するすべてのvalueを取得 |
| *.has(key) | keyが存在するか否か |
| *.keys() | keyの配列を取得 |
| *.values() | valueの配列を取得 |
| *.set(key, value) | (key,value)の組をクエリに追加 |
| *.sort() | key基準でクエリをソート |
| *.toString() | URL文字列に変換 |
