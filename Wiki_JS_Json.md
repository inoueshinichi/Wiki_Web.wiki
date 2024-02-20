# JSON形式のHTMLリクエスト/レスポンス
+ Content-Type: application/json; charset=utf-8;
+ json形式自体がutf-8,utf-16,utf-32の文字列エンコードのみで、最初の4バイトを確認して自動エンコード判定できる.
+ 特別な理由がない限りutf-8にする.
+ HTMLとブラウザの組み合わせでは, このフォーマットで送信できない.
+ JSのAjax通信が基本.
+ JSONフォーマットは文字列なので, バイナリデータはBase64に変換する. もしくは, Blobフォーマットとして別にして送る.
