# CSSのセレクタ式

## 参考
+
+

## セレクタ式を用いてJSからDOMを取得する方法
+ `document.querySelector({セレクタ式})`

## セレクタ式

### 基本
| シンボル | 取得するDOM |
| :-- | :-- |
| * | すべてのDOM要素 |
| #{id} | 指定idをもつDOM要素 |
| .{class} | 指定classをもつDOM要素 |
| {tag} | 指定tagをもつDOM要素 |

### 階層
| シンボル | 取得するDOM |
| :-- | :-- |
| {parent} > {child} | 要素parentの子要素child |
| {ancestor} {descendant} | 要素ancestorの子孫要素descendant |
| {prev} + {next} | 要素prev直後の要素next |
| {prev} ~ {siblings} | 要素prev以降の兄弟要素siblings |


### フィルタ
| シンボル | 取得するDOM | 例 |
| :-- | :-- | :-- |
| : root | ドキュメントルート | :root |
| : not({elem}) | 要素elemにマッチしない要素 | div: not(.sub) |
| : lang({lang}) | 指定した言語をもつ全ての要素 | : lang(ja) |
| : empty | 子要素をもたいない要素 | div: empty |
| [{attr}] | 指定した属性attrを持つ要素 | input [type] |
| [{attr}={value}] | 属性attrがvalueに等しい要素 | input [type="button"] |
| [{attr}^={value}] | 属性attrがvalueから始まる要素 | a [href="https://"] |
| [{attr}$={value}] | 属性attrの末尾がvalueで終わる要素 | img [src$=".gif"] |
| [{attr}*={value}] | 属性attrがvalueを含む要素 | div [title*="tiny-tank"] |
| [selector1][selector2][selector3] | すべてのセレクタフィルタにマッチする要素 | img [src][alt] |

