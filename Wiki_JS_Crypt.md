# ハッシュや認可トークンの生成
+ ハッシュ値の計算にはSHA512が基本.
+ アプリ特有のソルト(salt)をハッシュ関数の入力に追加する.
+ 認可トークンは, ユーザ名 + 暗号化されたパスワード + 時間などをもとに作成する

## 参考
+
+ 

## ハッシュ値の作成
+ SHA(Simple Hash Algorithm) 512bitを使う

```
function getHash(passwd) {
  const salt = "::EVuCM0QwfI48Krpr"; // アプリ固有
  const crypt = require('node:crypto');
  const hash = cropto.createHash('sha512');
  hash.update(passwd + salt);
  return hash.digest('hex');
}
```

