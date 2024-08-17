# JSのRegExpオブジェクト 

## 参考
+ 
+ 

## Webに特有のパターン
```
// JS

// emailパターン
let email = `/^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:¥.[a-zA-Z0-9-]+)*$/`

// ASCII以外のパターン
let no_ascii = /[^¥u0020-¥u0070e]+/g

// 電話番号パターン
let tel = /^[0-9()+]+$/

// 郵便番号
let zipcode = /^(¥d{3}-?¥d{4}|¥d{7})$/

// URLパターン
let url = /^https?(:\/\/[-_.!~*'()a-zA-Z0-9;/?:@&=+$,%#]+)$/
```

## RegExp
+ JSにおける正規表現
+ 基本: `let reg = new RegExp({pattern}, {options})`

### オプション(options)
| オプション文字列 | 意味 |
| :-- | :-- |
| g | 文字列全体に対してマッチする |
| i | 大文字と小文字を区別する |
| m | 複数行検索に対応する |
| s | 「.」が行末文を含む任意の文字にマッチする(単一行モード) |
| u | UNICODE対応 (ほぼ必須) |
| d | マッチング範囲を記録する |
| y | lastIndexプロパティで指定した位置らのみマッチする |

```
// リテラル構文
let url_p_1 = /http(s)?:\/\/([\\w-]+\\.)+(\/[\w-.\/?%&=]*)?/gi

// コンストラクタ構文
let url_p_2 = new RegExp('http(s)?://([\\w-]+\\.)+[\\w-]+(\\w-./?%&=)*)?', "gi")
```

## 全体マッチ判定
+ RegExp.test({str})
+ 戻り値は, bool
```
let zipcode_ptn = /[0-9]{3}(-)?[0-9]{4}/
const my_zipcode = 123-4567
if (zipcode_ptn(my_zipcode)) {
  console.log(`${my_zipcode} is match.`)
}
```

## マッチする部分文字列の探索

### String.search
+ 基本: `RegExp.search({str})`
+ 戻り値 : ahead index > 0 if MATCH else -1

### String.match
+ 基本 : `String.({pattern})`
+ 戻り値 : マッチした部分文字列

#### gオプションを外した場合のString.matchの挙動
```
| 0 |・・・最初に一致した文字列全体
| 1 |・・・サブマッチ文字列[1] : ()に対する複数回マッチしたら最後のみ
| 2 |・・・サブマッチ文字列[2]
| 3 |
| : |
| N |
```
+ 拡張プロパティ
+ index: マッチした文字列の位置
+ input: 検索対象文字列　
+ groups: 名前付きキャプチャグループにマッチした文字列





