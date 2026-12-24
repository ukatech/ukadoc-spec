# `\_b[ファイルパス,x,y]`

**カテゴリ:** balloon、文本命令

将图像贴到 balloon 的 XY 坐标处。图像显示在文字下方。<br />
x,y 是从 balloon 图像左上角起算的像素数。省略时使用当前文字显示位置。<br />
※仅 SSP 支持在 x 中写入 `centerx`、在 y 中写入 `centery`，使所贴图像的中心位于 balloon 图像的中心（宽度／高度的一半）。<br />
左上角像素的颜色将作为透明色。<br />
\[执行该命令的 ghost 的文件夹\]/ghost/master 是基准文件夹。<br />
※仅 SSP 支持用 base64 编码或 exe/dll 资源代替文件名来指定图像，[※参见下文](note-1.md#補足)。<br />
※仅 SSP 支持指定图像 URL。<br />
※仅 SSP 也会搜索 plugin 文件夹内的文件。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\_b[image\test.png,50,100]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/master/imageフォルダにあるtest.pngを左上のpixelを透過色として、バルーン内座標X:50,Y:100に表示する。
```

```sakurascript
\_b[image\test.png,centerx,centery]test.pngを、バルーンの中央に表示する。
```
