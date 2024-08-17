# JSによるHTMLのFormの取り扱い

## 参考
+ 
+ 

## Formへのアクセス
```
// HTML
<form>
  <label for="file">ファイル:</label>
  <input id="file" type="file" multiple/>
  <label for="text_file">テキストファイル:</label>
  <input id="text_file" type="file" />
  <input id="txt_file_btn" type="button" value="内容を表示 />
</form>
<hr/>
<p id="text_file_result"></p>

// JS (ファイルの取得)
let inFileElem = document.getElementeById("file")
inFileElem.addEventListener('change', () => {
  // アップロードされたファイルを取得
  FileList fileList = inFileElem.files // Upされたファイル群(リスト)
  
  // FileListから順にファイル(File)を取得する
  for (let file of fileList) {
    console.log(`
            ファイル名: ${file.name}
            種類: ${file.type}
            サイズ: ${file.size/1024}KB
            最終更新日: ${new Date(file.lastModified)}
    `)
  }
}, false)


// テキストファイルの内容を取得してFormに表示
let txtFileElem = document.getElementById("text_file")
let fileReader = new FileReader()

// テキストファイル読み込み時のイベント
fileReader.addEventListener('load', () => {
  let txtRelElem = document.getElementById("test_file_result")
  txtRelElem.textContext = fileReader.result
}, false)

// ボタンクリック時のイベント
let btnElem = document.getElementById("txt_file_btn")
btnElem.addEventListener('click', () => {
  fileReader.readAsText(txtFileElem.files[0], 'UTF-8')
}, /*キャプチャフェーズ実行*/true)

// テキストファイル読み込み失敗時のイベント
fileReader.addEventListener('error', () => {
  console.log(`[ERROR] ${fileReader.error.message}`
}, false)
```


