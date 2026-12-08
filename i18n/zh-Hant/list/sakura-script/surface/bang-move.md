# `\![move]`

**カテゴリ:** surface 指令

移動至指定座標。[※參見下文](bang-moveasync.note.md)

以 `--event=`（`--async=` 意義相同）指定 ID 時，可透過 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收移動結束（完成或中斷）時的位置、剩餘移動量及經過時間。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
