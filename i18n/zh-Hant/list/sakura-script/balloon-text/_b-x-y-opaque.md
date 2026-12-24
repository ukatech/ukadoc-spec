# `\_b[ファイルパス,x,y,opaque]`

**カテゴリ:** balloon、文字指令

將圖片貼在 balloon 的 XY 座標位置。圖片顯示在文字下方。<br />
顯示時不將左上角的顏色設為透明。<br />
以\[執行此指令的 ghost 資料夾\]/ghost/master為基準資料夾。<br />
※可使用 base64 編碼資料或 exe/dll 資源指定圖片，而非檔案名稱，[※參見下文](note-1.md#補足)。

x,y 的意義及省略時的值與[`\_b[ファイルパス,x,y]`](_b-x-y.md)相同。

**対応:** SSP

## 記述例

```sakurascript
\_b[..\..\shell\master\surface0.png,0,15,opaque]本体側バルーンに、[実行したゴーストのフォルダ]/shell\masterフォルダにあるsurface0.pngを、バルーン内座標X:0,Y:15に、透過せずに表示する。
```
