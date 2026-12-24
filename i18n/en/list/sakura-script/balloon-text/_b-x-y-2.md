# `\_b`\[file path,x,y,[options](note-1.md#_bファイルパスについて),options...\]

**カテゴリ:** Balloon, text command

Pastes an image at the XY coordinates in the balloon.<br />
\[Executing ghost's folder\]/ghost/master is the base folder.<br />
A base64-encoded image or an exe/dll resource can be specified instead of a file name; [see below](note-1.md#補足).

For available options, [see below](note-1.md#_bファイルパスについて).

The meaning of x,y and their default values are the same as for [`\_b[ファイルパス,x,y]`](_b-x-y.md).

**対応:** SSP

## 記述例

```sakurascript
\_b[test.png,10,20,--option=use_self_alpha,--clipping=100 30 150 90,--option=foreground]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/masterフォルダにあるtest.pngを、バルーン内座標X:10,Y:20に、ファイルの透過情報付きpngとして、画像の横100～150pixel縦30～90pixelの範囲を、バルーンの文字の上に表示する。
```
