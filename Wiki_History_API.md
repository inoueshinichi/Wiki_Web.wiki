### History API
ブラウザーのセッション履歴、現在のページが読み込まれたタブ・フレームで訪問したページを操作する。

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
| window.history.go(int) | 現在のページから相対位置指定で移動する. 履歴スタックの範囲外を指定した場合, 何も起きない. |
| window.history.pushState({obj}, {title}, {url}) | 指定したデータ(obj), タイトル, URLをセッション履歴に追加する. |
| window.history.replaceState({obj}, {title}, {url}) | 履歴スタックの最上位項目を指定したデータ(obj),タイトル,URLで更新する |
+ safariブラウザ以外はタイトル引数を無視する

## 履歴項目の追加と修正
+ 下記3つが主役
+ pushState()メソッド
+ replaceState()メソッド
+ "popstate"イベント

### 注意点
pushState()メソッドを使うことで,<br />
履歴状態を変更した後に生成されるXMLHttpRequestオブジェクトの<br />
HTTPヘッダーの中のリファラも変更される. <br />
リファラはXHRが生成された時点でthisとなるウィンドウのURLとなる. <br />

```
// e.g. 

const stateObj = { foo: "bar" };
window.history.pushState(stateObj, "title", "https://mozilla.org/bar.html");

```
+ 上記コードが`https://mozilla.org/foo.html`で実行されたと想定.
+ URLバーには`https://mozila.org/bar.html`と表示されるが, ブラウザーはbar.htmlをLoadすることはなく, その存在チェックもしない.
+ ユーザーが`https://google.com`に移動し, それから「戻る」ボタンをクリックした時, URLバーは`https://mozilla.org/bar.html`を表示する.
+ window.history.stateは、stateObjになる.
+ "popstate"イベントは, ページの再ロードのみで有効なため, pushState(), replaceState()では発行されない.

```
                     URLスタック
          --------------------------------
          |                              |
          --------------------------------
          |.                             |
          --------------------------------
          |.                             |
          --------------------------------
 URLバー → | https://mozilla.org/foo.html | ← 表示ページ
          --------------------------------
   
                        ↓ window.history.pushState({}, '', "https://mozilla.org/bar.html");

                     URLスタック
          --------------------------------
          |                              |
          --------------------------------
          |.                             |
          --------------------------------
 URLバー → | https://mozilla.org/bar.html |
          --------------------------------
          | https://mozilla.org/foo.html | ← 表示ページ
          --------------------------------

                        ↓ <a href="https://google.com"></a>

                     URLスタック
          --------------------------------
          |                              |
          --------------------------------
 URLバー → | https://google.com/          | ← 表示ページ
          --------------------------------
          | https://mozilla.org/bar.html |
          --------------------------------
          | https://mozilla.org/foo.html | 
          --------------------------------

                         ↓ window.history.back()

                     URLスタック
          --------------------------------
          |                              |
          --------------------------------
          |                              | 
          --------------------------------
 URLバー → | https://mozilla.org/bar.html | ← 表示ページ // window.history.pushState()でスタックされたものが, 
          --------------------------------            // popされる時, "popstate"イベントが発生する.
          | https://mozilla.org/foo.html | 
          --------------------------------

                        ↓ window.history.back()

                     URLスタック
          --------------------------------
          |                              |
          --------------------------------
          |                              | 
          --------------------------------
          |                              | // "popstate"イベントが発生!
          --------------------------------
 URLバー → | https://mozilla.org/foo.html | ← 表示ページ
          --------------------------------

```
