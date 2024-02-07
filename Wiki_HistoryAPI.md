### History API
ブラウザーのセッション履歴、現在のページが読み込まれたタブ・フレームで訪問したページを操作す。

## 参考
+
+

## プロパティ
| プロパティ | 説明 |
| :-- | :-- |
| window.history.length | ページのスタック（履歴）数. 新しいタブでロードしたページのこのプロパティは1. |
| window.history.scrollRestoration | ページ復元時にスクロール状態も復元するか否か(auto or manual) |
| window.state | 履歴スタックの最上位を覗き見(Peek)する(any型) |

## メソッド
| メソッド | 機能 |
| :-- | :-- |
| window.history.back() | 非同期処理 ブラウザの戻るボタンと同じ効果 |
| window.history.go(-1) | window.history.back()と同じ |
| window.history.forward() | 非同期処理 ブラウザの進むボタンと同じ効果 |
| window.history.go(1) | 非同期処理 window.history.forward()と同じ効果 |
| window.history.go(int) | 現在のページから相対位置指定で移動する。履歴スタックの範囲外を指定した場合、何も起きない |
| window.history.pushState({obj}, {title}, {url}) | 指定したデータ(obj)、タイトル、URLをセッション履歴に追加する。|
| window.history.replaceState({obj}, {title}, {url}) | 履歴スタックの最上位項目を指定したデータ(obj)、タイトル、URL で更新する |
+ safariブラウザ以外はタイトル引数を無視する


