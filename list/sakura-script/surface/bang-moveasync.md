# `\![moveasync]`

**カテゴリ:** サーフェスコマンド

現スコープのキャラクターを、指定した位置まで動かす。[`\![move]`](bang-move.md)と違い、移動の終わりを待たずにスクリプトの続きを実行する。引数と省略時の値は`\![move]`と同じ。図つきの説明は[※下記参照](bang-moveasync.note.md)。

`\![moveasync]`は、動作途中に`\![moveasync,cancel]`で停止することができる。停止した位置と残りの移動量は、`--event=`で指定すれば[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)で受け取れる。\[2.9.45\]

**対応:** SSP

## 記述例

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が、現在表示されているモニタの右上(screen,right.top)から数えて、左方向に175pixel下方向に400pixelの座標に、サーフェスの右下ピクセルを合わせた位置(right.bottom)へ、5秒で移動しようとする。
```

```sakurascript
\1\![moveasync,--X=-175,--Y=400,--time=5000,--base=screen,--base-offset=right.top,--move-offset=right.bottom]相方側が移動開始。\![moveasync,cancel]ここで移動キャンセル。移動中に、別のイベントが発生しその中でキャンセルのさくらスクリプトが実行された場合も、移動をキャンセルできる。ダブルクリックすると移動を中断する、という演出などに使える。
```
