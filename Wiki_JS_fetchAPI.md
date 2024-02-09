# JSのfetchAPIの扱い方

## 参考
+ 
+ referrerPolicy https://developer.mozilla.org/ja/docs/Web/HTTP/Headers/Referrer-Policy

## 基本
+ `fetch(Requestオブジェクト)`=`fetch({ url: '{Url}', options: { ... }})`
```
const url: string = "{Url}";

const headers = new Headers();
headers.setHeader("Key1", "Value1");
headers.setHeader("Key2", "Value2");
...

const options = {
  method: "GET/POST/PUT/DELETE/OPTIONS/HEAD/TRACE/CONNECT/PATCH",
  mode: "cors/no-cors/same-origin",
  credentials: "same-origin/include/omit",
  cache: "default/no-cache/reload/force-cache/no-store/only-if-cached",
  redirect: "follow/manual/error",
  refrerrerPolicy: "no-referrer/no-referrer-when-downgrade/origin/origin-when-cross-origin/same-origin/strict-origin/strict-origin-when-cross-origin/unsafe-url",
  referrer: "about:client/空文字列/同一オリジン", // USVStringでリクエストのリファラーを指定
  integrity: {取得するリソースのハッシュ値を指定},
  headers: Headersオブジェクト,
  body: any
}

const request = new Request({ url, options });

// その1
fetch(request)
  .then((res) => {
    // statement
  })
  .catch((err) => {
    // statement
  })
  .finally(() => {
    // statement
  });

// その2
const promise = fetch(request);
promise.then((res) => { // statement }).catch((err) => { // statement }).finally(() => { // statement });

// その3
async function testFetch() => {
  const result = await fetch(request);
  return result;
}
```

## referrPolicy
+ HTTPリクエストヘッダでリファラー情報をどれだけ含めるかを制御する

| 項目 | 説明 |
| :-- | :-- |
| no-referrer | - |
| no-referrer-when-downgrade | - |
| origin | - |
| origin-when-cross-origin | - |
| same-origin | - |
| strict-origin | - |
| strict-origin-when-cross-origin | - |
| unsafe-url | - |


