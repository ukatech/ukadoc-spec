# `\![move]`

**カテゴリ:** surface 指令

將目前 scope 的角色移動至指定位置。指令碼會暫停，直到移動結束。

所有引數皆可省略，書寫順序不限。附圖說明請[參閱下方](bang-moveasync.note.md)。

- **--X=水平距離**: 從原點向右的像素數。向左為負值。省略時不會水平移動。
- **--Y=垂直距離**: 從原點向下的像素數。向上為負值。省略時不會垂直移動。
- **--time=移動時間**: 單位為毫秒。省略時為 0（瞬間移動）。
- **--base=基準**: `screen`、`primaryscreen`、`me`、`global` 或 scope 編號等。省略時為 `screen`（目前所在螢幕的工作區域）。
- **--base-offset=基準中的點**: 作為原點的點。以 `X基準.Y基準` 的格式書寫。省略時為 `left.top`（左上）。
- **--move-offset=surface 中的點**: 對齊移動目的地的點。以 `X基準.Y基準` 的格式書寫。省略時為 `left.top`（左上）。
- **--option=選項**: `ignore-sticky-window` 等。省略時無選項。
- **--event=ID**: 透過 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收移動結束狀態（完成或中斷）、位置、剩餘移動量及經過時間。`--async=` 也相同。省略時不會觸發事件。\[2.9.45\]
- **--ease=緩動**: `linear`、`in`、`out`、`inout`。省略時為 `linear`（等速）。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=100,--time=500,--base=me]本体側が、いまの位置から右へ100ピクセル、0.5秒かけて移動する。
```

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
