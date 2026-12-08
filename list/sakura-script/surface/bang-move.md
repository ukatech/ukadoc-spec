# `\![move]`

**カテゴリ:** サーフェスコマンド

指定座標まで移動。[※下記参照](bang-moveasync.note.md)

`--event=`（`--async=`も同じ意味）でIDを付けると、移動の終わり（完了・中断）・位置・残りの移動量・経過時間を[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)で受け取れる。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
