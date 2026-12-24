# `\_b[ファイルパス,x,y,opaque]`

**カテゴリ:** Balloon, text command

Pastes an image at the XY coordinates in the balloon. The image appears below the text.<br />
Displays the image without making the top-left color transparent.<br />
\[Executing ghost's folder\]/ghost/master is the base folder.<br />
A base64-encoded image or an exe/dll resource can be specified instead of a file name; [see below](note-1.md#補足).

The meaning of x,y and their default values are the same as for [`\_b[ファイルパス,x,y]`](_b-x-y.md).

**対応:** SSP

## 記述例

```sakurascript
\_b[..\..\shell\master\surface0.png,0,15,opaque]本体側バルーンに、[実行したゴーストのフォルダ]/shell\masterフォルダにあるsurface0.pngを、バルーン内座標X:0,Y:15に、透過せずに表示する。
```
