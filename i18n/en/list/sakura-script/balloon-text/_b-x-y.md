# `\_b[ファイルパス,x,y]`

**カテゴリ:** Balloon, text commands

Places an image at the specified XY coordinates in the balloon. The image appears beneath the text.<br />
x,y are pixel offsets from the top-left corner of the balloon image. If omitted, the current text display position is used.<br />
In SSP only, specifying `centerx` for x and `centery` for y places the center of the image at the center of the balloon image (half its width and height).<br />
The color of the top-left pixel is used as the transparent color.<br />
\[Running ghost's folder\]/ghost/master is the base folder.<br />
In SSP only, a base64-encoded image or an exe/dll resource can be specified instead of a filename; [see below](note-1.md#補足).<br />
In SSP only, an image URL can be specified.<br />
In SSP only, files in the plugin folder are also searched.

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\_b[image\test.png,50,100]本体側バルーンに、[実行したゴーストのフォルダ]/ghost/master/imageフォルダにあるtest.pngを左上のpixelを透過色として、バルーン内座標X:50,Y:100に表示する。
```

```sakurascript
\_b[image\test.png,centerx,centery]test.pngを、バルーンの中央に表示する。
```
