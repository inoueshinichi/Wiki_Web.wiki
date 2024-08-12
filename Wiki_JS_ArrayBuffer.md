# ArrayBufferの使い方

## 参考
+ 
+ 

## ArrayBuffer
+ 一般的な生のバイナリデータを表現する
+ 直接ArrayBufferをR/Wすることはできない
+ 操作するには, `DataView` or `TypedArray群`を介して操作する
+ maxByteLengthオプションを指定してコンストラクタで生成することで, サイズ可変にできる.
+ resizableプロパティでサイズ変更の可否をチェックできる
+ resize()メソッドで新しいサイズを割り当てることができる(0初期化)

### コンストラクタ
+ ArrayBuffer()

### 静的プロパティ
+ get_ArrayBuffer[@@species] : 派生オブジェクトを作成する際に使用するコンストラクタ関数