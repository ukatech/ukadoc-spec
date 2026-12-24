# `\![move]`

**カテゴリ:** Surface command

Moves the character in the current scope to the specified position. The script pauses until the movement ends.

All arguments are optional and can be specified in any order. For an illustrated explanation, [see below](bang-moveasync.note.md).

- **--X=horizontal distance**: The number of pixels to the right of the origin. Negative values move left. If omitted, there is no horizontal movement.
- **--Y=vertical distance**: The number of pixels below the origin. Negative values move up. If omitted, there is no vertical movement.
- **--time=movement time**: In milliseconds. Defaults to 0 (instant movement).
- **--base=reference**: `screen`, `primaryscreen`, `me`, `global`, a scope number, etc. Defaults to `screen` (the work area of the current monitor).
- **--base-offset=point within the reference**: The point to use as the origin. Write it as `X基準.Y基準`. Defaults to `left.top` (top left).
- **--move-offset=point within the surface**: The point to align with the destination. Write it as `X基準.Y基準`. Defaults to `left.top` (top left).
- **--option=option**: `ignore-sticky-window`, etc. Defaults to none.
- **--event=ID**: Receives the movement result (completion or interruption), position, remaining movement, and elapsed time through [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md). `--async=` works the same way. If omitted, no event is triggered. \[2.9.45\]
- **--ease=easing**: `linear`, `in`, `out`, or `inout`. Defaults to `linear` (constant speed). \[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=100,--time=500,--base=me]本体側が、いまの位置から右へ100ピクセル、0.5秒かけて移動する。
```

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
