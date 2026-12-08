# `\![move]`

**カテゴリ:** surface 命令

移动到指定坐标。[※参见下文](bang-moveasync.note.md)

通过 `--event=`（`--async=` 含义相同）指定 ID 后，可在移动结束（完成或中断）时通过 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收位置、剩余移动量和经过时间。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
