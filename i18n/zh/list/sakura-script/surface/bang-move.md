# `\![move]`

**カテゴリ:** surface 命令

将当前 scope 的角色移动到指定位置。脚本会暂停，直到移动结束。

所有参数均可省略，书写顺序不限。带图说明请参阅[※下文](bang-moveasync.note.md)。

- **--X=横向距离**: 从原点向右的像素数。向左为负值。省略时不横向移动。
- **--Y=纵向距离**: 从原点向下的像素数。向上为负值。省略时不纵向移动。
- **--time=移动时间**: 单位为毫秒。省略时为 0（瞬间移动）。
- **--base=基准**: `screen`、`primaryscreen`、`me`、`global` 或 scope 编号等。省略时为 `screen`（当前所在显示器的工作区域）。
- **--base-offset=基准中的点**: 作为原点的点。以 `X基準.Y基準` 格式书写。省略时为 `left.top`（左上角）。
- **--move-offset=surface 中的点**: 与移动目标位置对齐的点。以 `X基準.Y基準` 格式书写。省略时为 `left.top`（左上角）。
- **--option=选项**: `ignore-sticky-window` 等。省略时无选项。
- **--event=ID**: 通过 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收移动结束情况（完成或中断）、位置、剩余移动量和经过时间。`--async=` 也一样。省略时不触发事件。\[2.9.45\]
- **--ease=缓动**: `linear`、`in`、`out`、`inout`。省略时为 `linear`（匀速）。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=100,--time=500,--base=me]本体側が、いまの位置から右へ100ピクセル、0.5秒かけて移動する。
```

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
