# JSのFormDataオブジェクトの基本

## 参考
+
+

## 基本
+ FormDataはhtml文書とJSスクリプトの2種類で定義できる.
+ html文書の場合, `<form></form>`タグを使う.
+ JSスクリプトの場合, `FormData`オブジェクトを使う.
+ リクエスト(ボディ)のデータ形式(Content-Type)は, 3種類定義できる. 
1. `text/plane`
2. `application/x-www-form-urlencoded`
3. `multipart/form-data`

### HTML定義の場合
```
<form id="form">
  <input type="text" name="text1" value="foo" />
  <input type="text" name="text2" value="bar" />
  <input type="text" name="text3" value="baz" />
  <input type="checkbox" name="check" value="save" checked disabled />
  <button name="intent" value="save">Save</button>
  <button name="intent" value="saveascopy>Save As Copy</button>
</form>

<output id="output"></output>
```

### JS定義の場合
```
const formElement = document.getElementById("form");
const submitterElement = document.getElementById("button[value=save]");
const formData = new FormData(formElement, submitterElement);
const outputElement = document.getElementById("output");

for (const [key, value] of formData) {
  output.textContent = `${key}: ${value}`;
}
```

### FormData
+ フォームフィールドを(key,value)形式で保存する
+ `const formData = new FormData(), FormData(formElement), FormData(formElement, submitterElement/*送信ボタン*/)`

```
const formData: FormData = new FormData();
                        // new FormData(formElement);
                        // new FormData(formElement, submitter/*送信ボタン*/);

const reqHeaders: Headers = new Headers();
reqHeaders.setHeader('Content-Type', 'application/x-www-form-urlencoded');

fetch(url, {
  method: "POST", // or "GET"
  headers:, reqHeaders,
  body: formData
})
.then((res: Response) => {
  if (res.ok) {
    return res.blob();
  } else {
    return new Error("Response Error");
  }
})
.catch((err: Error) => {
  console.error(err);
})
.finally(() => {
  console.log('[Done]');
});
```

| メソッド | 説明 |
| :-- | :-- |
| *.append(key, value) | (key,value)形式で登録 |
| *.append(key, value, filename) | ファイルを登録する場合 |
| *.delete(key) | 要素を削除 |
| *.entries() | (key, value)形式のイテレータを返す |
| *.get(key) | keyに該当する最初のvalueを取得する |
| *.getAll(key) | keyに該当するすべてのvalueを取得する |
| *.has(key) | ペアが存在するか |
| *.keys() | すべてのkeyのイテレータを返す |
| *.set(key, value[, filename]) | 要素を登録 |
| *.values() | valueのイテレータを返す |
