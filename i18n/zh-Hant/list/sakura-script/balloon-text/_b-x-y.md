# `\_b[ファイルパス,x,y]`

**カテゴリ:** balloon、文字指令

將圖片貼到 balloon 的 XY 座標位置。圖片會顯示在文字下方。<br />
x,y 是以 balloon 圖片左上角為基準的像素數。省略時為目前的文字顯示位置。<br />
※僅 SSP 可在 x 指定 `centerx`、y 指定 `centery`，使貼上圖片的中央對齊 balloon 圖片的中央（寬度／高度的一半）。<br />
左上角像素的顏色會成為透明色。<br />
\[執行此指令的 ghost 資料夾\]/ghost/master 為基準資料夾。<br />
※僅 SSP 可使用 base64 編碼或 exe/dll 資源取代檔案名稱，作為圖片指定，[※參見下方](note-1.md#補足)。<br />
※僅 SSP 可指定圖片 URL。<br />
※僅 SSP 也會搜尋 plugin 資料夾內的檔案。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\_b[image\test.png,50,100]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/master/imageフォルダにあるtest.pngを左上のpixelを透過色として、バルーン内座標X:50,Y:100に表示する。
```

```sakurascript
\_b[image\test.png,centerx,centery]test.pngを、バルーンの中央に表示する。
```
