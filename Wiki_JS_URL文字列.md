# URL文字列(%エンコード文字列)の扱い方
+ window.encodeURIComponent() 文字列(utf-8) -> URL文字列
+ window.decodeURIComponent() URL文字列 -> 文字列(utf-8)
+ URLオブジェクト
+ URLSearchParamsオブジェクト

## 参考
+

## URL文字列(%エンコード文字列)
+ URLパスで扱えない(`[a-z_.#?=&]`以外の文字列)は, `%HEX`に置き換える方式

### URLで利用できる文字セット
| 文字 | %文字 |
| :-- | :-- |
| A-Z | |
| a-z | |
| 0-9 | |
| - | |
| . | |
| _ | |
| ~ | %7E |
| % | |
| & | |
| ? | %3F |
| ! | |
| * | |
| ' | %27 |
| ( | %28 |
| ) | %29 |
| ; | %3B |
| : | %3A |
| @ | %40 |
| = | %3D |
| + | |
| $ | |
| ` | %60 |
| / | %2F |
| (空白) | %20 |
| " | %22 |
| # | %23 |
| % | %25 |
| [ | %5B |
| ] | %5D |
| < | %3C |
| > | %3E |
| `|` | %27 |
| { | %7B |
| } | %7D |
| ^ | %5E |

### URL文字セット以外
+ 文字コード(UTF-8)に変換後, 各1バイトを16進数で表現し, 先頭に%をつけたもの.

```
e.g.
さとう (文字)
↓ UTF-8エンコード
E38195 E381A8 E38186 (16進数)
↓ 1バイトごとに%をつける
%E3%81%95 %E3%81%A8 %E3%81%86

```

## window.encodeURIComponent()とwindow.decodeURIComponent()
```
  const name = "いのうえしんいち";
  const encName = window.encodeURIComponent(name);
  const url = `https://your/origin/path/to/${encName}`;
  const decName = window.decodeURIComponent(encName);
```

## URLオブジェクトの基本


## URLSearchParamsオブジェクトの基本
```
const urlSearchParams = new URLSearchParams();
urlSearchParams.append('userid', '20240128');
urlSearchParams.append('passwd', 'パスワード');
console.log('Number of query params', urlSearchParams.size);

const url = origin + '/' + '?' + urlSearchParams; 
// console.log(urlSearchParams.toString()); // userid=20240128&passwd=パスワード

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
| *.toString() | 通常の文字列を取得? |
