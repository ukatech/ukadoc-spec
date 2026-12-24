# `\![moveasync]`

**カテゴリ:** surface 指令

將目前 scope 的角色移動至指定位置。與 [`\![move]`](bang-move.md) 不同，不會等待移動結束，便會繼續執行指令碼。引數與省略時的值和 `\![move]` 相同。附圖說明請[參閱下方](bang-moveasync.note.md)。

`\![moveasync]` 可在移動途中使用 `\![moveasync,cancel]` 停止。若透過 `--event=` 指定，便可透過 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收停止位置與剩餘移動量。\[2.9.45\]

**対応:** SSP

## 記述例

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が、現在表示されているモニタの右上(screen,right.top)から数えて、左方向に175pixel下方向に400pixelの座標に、サーフェスの右下ピクセルを合わせた位置(right.bottom)へ、5秒で移動しようとする。
```

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が移動開始。\![moveasync,cancel]ここで移動キャンセル。移動中に、別のイベントが発生しその中でキャンセルのさくらスクリプトが実行された場合も、移動をキャンセルできる。ダブルクリックすると移動を中断する、という演出などに使える。
```
