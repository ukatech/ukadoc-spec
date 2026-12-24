# `\_b[ファイルパス,x,y,opaque]`

**カテゴリ:** balloon、文本命令

将图像贴到 balloon 的 XY 坐标处。图像显示在文字下方。<br />
显示时不将左上角的颜色设为透明。<br />
以\[执行该命令的 ghost 文件夹\]/ghost/master为基准文件夹。<br />
※可以使用 base64 编码或 exe/dll 资源代替文件名指定图像，[※参见下文](note-1.md#補足)。

x,y 的含义和省略时的值与[`\_b[ファイルパス,x,y]`](_b-x-y.md)相同。

**対応:** SSP

## 記述例

```sakurascript
\_b[..\..\shell\master\surface0.png,0,15,opaque]本体側バルーンに、[実行したゴーストのフォルダ]/shell\masterフォルダにあるsurface0.pngを、バルーン内座標X:0,Y:15に、透過せずに表示する。
```
