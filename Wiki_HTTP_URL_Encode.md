# URLエンコード文字列
+ 別名%エンコード
+ UTF-8

## 参考
+ https://www.sejuku.net/blog/58913
+

## URLの文字列
+ URLにはLaten1文字セットしか使えない
+ 日本語などLaten1文字セットに属しない文字をつかう場合エンコードが必要

### エンコードとデコード
#### エンコード
+ window.encodeURIComponent(string) : すべての文字列をエンコードする
+ encodeURI(string) : URIにおける特殊文字はエンコードしない

#### デコード
+ window.decodeURIComponent(encString)
+ decodeURI(encString)

```
// JS UTF-16
const hello: string = "ありがとうございます";
// URL Enc
const urlEncHello: string = window.encodeURIComponent(hello); // URIにおいて特別な意味を持つ予約文字「/」「:」「&」「+」「=」などもエンコードする
const urlEncHello: string = encodeURI(hello); // URIにおいて特別な意味を持つ予約文字「/」「:」「&」「+」「=」などに関してはエンコードを行わない

// URL Dec
const decHello: string = window.decodeURIComponent(urlEncHello);
const decHello: string = decodeURI(urlEncHello);

あ : \e3\x81\x83
り : \e3\x82\x8a
が : \e3\x81\x8c
と : \e3\x81\''
う : \e3\x81\x86
ご : \e3\x81\x94
ざ : \e3\x81\x96
い : \e3\x81\x84
ま : \e3\x81\3/4
す : \e3\x81\x99
```
