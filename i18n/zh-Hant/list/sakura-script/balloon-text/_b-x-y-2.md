# `\_b`\[檔案路徑,x,y,[選項](note-1.md#_bファイルパスについて),選項...\]

**カテゴリ:** balloon、文字指令

將圖片貼在 balloon 的 XY 座標位置。<br />
以\[執行此指令的 ghost 資料夾\]/ghost/master為基準資料夾。<br />
※可使用 base64 編碼資料或 exe/dll 資源指定圖片，而非檔案名稱，[※參見下文](note-1.md#補足)。

可指定的選項請[※參見下文](note-1.md#_bファイルパスについて)。

x,y 的意義及省略時的值與[`\_b[ファイルパス,x,y]`](_b-x-y.md)相同。

**対応:** SSP

## 記述例

```sakurascript
\_b[test.png,10,20,--option=use_self_alpha,--clipping=100 30 150 90,--option=foreground]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/masterフォルダにあるtest.pngを、バルーン内座標X:10,Y:20に、ファイルの透過情報付きpngとして、画像の横100～150pixel縦30～90pixelの範囲を、バルーンの文字の上に表示する。
```
