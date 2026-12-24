# `\![moveasync]`

**カテゴリ:** surface 命令

将当前 scope 的角色移动到指定位置。与 [`\![move]`](bang-move.md) 不同，此命令不等待移动结束，直接继续执行脚本。参数及省略时的值与 `\![move]` 相同。带图说明请参阅[※下文](bang-moveasync.note.md)。

`\![moveasync]` 可在移动过程中通过 `\![moveasync,cancel]` 停止。若通过 `--event=` 指定，可通过 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) 接收停止位置和剩余移动量。\[2.9.45\]

**対応:** SSP

## 記述例

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が、現在表示されているモニタの右上(screen,right.top)から数えて、左方向に175pixel下方向に400pixelの座標に、サーフェスの右下ピクセルを合わせた位置(right.bottom)へ、5秒で移動しようとする。
```

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が移動開始。\![moveasync,cancel]ここで移動キャンセル。移動中に、別のイベントが発生しその中でキャンセルのさくらスクリプトが実行された場合も、移動をキャンセルできる。ダブルクリックすると移動を中断する、という演出などに使える。
```
