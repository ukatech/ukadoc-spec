# `\_b`\[文件路径,x,y,[选项](note-1.md#_bファイルパスについて),选项...\]

**カテゴリ:** balloon、文本命令

将图像贴到 balloon 的 XY 坐标处。<br />
以\[执行该命令的 ghost 文件夹\]/ghost/master为基准文件夹。<br />
※可以使用 base64 编码或 exe/dll 资源代替文件名指定图像，[※参见下文](note-1.md#補足)。

可指定的选项[※参见下文](note-1.md#_bファイルパスについて)。

x,y 的含义和省略时的值与[`\_b[ファイルパス,x,y]`](_b-x-y.md)相同。

**対応:** SSP

## 記述例

```sakurascript
\_b[test.png,10,20,--option=use_self_alpha,--clipping=100 30 150 90,--option=foreground]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/masterフォルダにあるtest.pngを、バルーン内座標X:10,Y:20に、ファイルの透過情報付きpngとして、画像の横100～150pixel縦30～90pixelの範囲を、バルーンの文字の上に表示する。
```
