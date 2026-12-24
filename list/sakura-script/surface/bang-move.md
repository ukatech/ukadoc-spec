# `\![move]`

**カテゴリ:** サーフェスコマンド

現スコープのキャラクターを、指定した位置まで動かす。移動が終わるまで、スクリプトは止まる。

引数はすべて省略でき、書く順番は自由。図つきの説明は[※下記参照](bang-moveasync.note.md)。

- **--X=横の距離**: 原点から右へ何ピクセルか。左は負の値。省略時は横に動かない。
- **--Y=縦の距離**: 原点から下へ何ピクセルか。上は負の値。省略時は縦に動かない。
- **--time=移動時間**: ミリ秒。省略時は0（瞬時に移動する）。
- **--base=基準**: `screen`・`primaryscreen`・`me`・`global`か、スコープの番号など。省略時は`screen`（いまいるモニタの作業領域）。
- **--base-offset=基準の中の点**: 原点にする点。`X基準.Y基準`で書く。省略時は`left.top`（左上）。
- **--move-offset=サーフェスの中の点**: 移動先に合わせる点。`X基準.Y基準`で書く。省略時は`left.top`（左上）。
- **--option=オプション**: `ignore-sticky-window`など。省略時はなし。
- **--event=ID**: 移動の終わり（完了・中断）・位置・残りの移動量・経過時間を[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)で受け取る。`--async=`でも同じ。省略時は発生しない。\[2.9.45\]
- **--ease=緩急**: `linear`・`in`・`out`・`inout`。省略時は`linear`（等速）。\[2.9.45\]

**対応:** SSP / CROW

## 記述例

```sakurascript
\![move,--X=100,--time=500,--base=me]本体側が、いまの位置から右へ100ピクセル、0.5秒かけて移動する。
```

```sakurascript
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]本体側が、画面の左下(screen,left.bottom)から数えて、右方向に80pixel上方向に400pixelの座標に、サーフェスの左上ピクセルを合わせた位置(left.top)へ、2.5秒かけて移動する。
```
