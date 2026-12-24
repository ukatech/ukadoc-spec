# `\![move]`、`\![moveasync]`について

キャラクターのウインドウを、指定した位置へ動かす。2つのタグの違いは、移動が終わるのを待つかどうかだけで、引数は同じである。

- **`\![move]`**: 移動が終わるまでスクリプトが止まる（同期）。
- **`\![moveasync]`**: 移動しながらスクリプトの続きを実行する（非同期）。`\![moveasync,cancel]`で途中で止められる。

`\![move,--X=X座標,--Y=Y座標,--time=移動時間,--base=基準,--base-offset=基準の中の点,--move-offset=サーフェスの中の点,--option=オプション,--event=ID,--ease=緩急]`

引数はどれも省略でき、順番も自由である。名前の大文字・小文字は区別しない（`--x=10`と書いてもよい）。SSP 2.3.85より前の書き方は[旧仕様の書き方](bang-moveasync.note.md#旧仕様の書き方)を参照。

## よく使う形

| したいこと | 書き方 |
|---|---|
| いまの位置から、右へ100ピクセル動かす | `\![move,--X=100,--time=500,--base=me]` |
| 画面の左端へ動かす（高さは変えない） | `\![move,--X=0,--time=500]` |
| 画面の右端へ動かす（高さは変えない） | `\![move,--X=0,--time=500,--base-offset=right.top,--move-offset=right.top]` |
| 相方側を、本体側の左隣へ動かす（高さは変えない） | `\1\![move,--X=0,--time=500,--base=0,--base-offset=left.top,--move-offset=right.top]` |
| 画面の中央へ動かす | `\![move,--X=0,--Y=0,--time=500,--base-offset=center.center,--move-offset=center.center]` |

## 位置の決まり方

次の順に決まる。

1. `--base=`で選んだ基準の、`--base-offset=`で選んだ点を原点にする。
2. 原点から`--X=`・`--Y=`だけ進む。Xは右、Yは下が正。左と上は負の値で書く。
3. 進んだ先に、動かすサーフェスの`--move-offset=`で選んだ点を合わせる。

![作業領域の左下から右へ80、上へ400ピクセル進んだ点に、サーフェスの左上を合わせる](../../../assets/image/move-position.svg)

`--X=`・`--Y=`を省略した方向には動かない。`0`は「原点に合わせる」という意味なので、省略とは違う。

!!! note "注"
    `\![set,alignmenttodesktop]`などで画面の端に吸着しているキャラクターは、吸着している方向（上下に吸着しているなら縦、左右に吸着しているなら横）には動かない。[既定の設定](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md)は下に吸着なので、縦に動かしたいときは、先に[`\![set,alignmenttodesktop,free]`](bang-set-alignmenttodesktop-free.md)を実行しておく。

## 引数

| 引数 | 省略時 | 内容 |
|---|---|---|
| `--X=`、`--Y=` | `fix` | 原点からの距離（ピクセル）。負の値も書ける。`fix`など、数値でない値なら、その方向には動かない |
| `--time=` | `0` | 移動にかける時間（ミリ秒）。`0`なら瞬時に移動する |
| `--base=` | `screen` | [基準](bang-moveasync.note.md#基準の選び方)。画面かキャラクター |
| `--base-offset=` | `left.top` | 基準の中の、原点にする[点](bang-moveasync.note.md#点の選び方) |
| `--move-offset=` | `left.top` | 動かすサーフェスの中の、合わせる[点](bang-moveasync.note.md#点の選び方) |
| `--option=` | なし | [オプション](bang-moveasync.note.md#オプションの種類)。複数書ける |
| `--event=` | なし（イベントは発生しない） | 移動の[完了イベント](bang-moveasync.note.md#完了イベント)のID。`--async=`でも同じ。\[2.9.45\] |
| `--ease=` | `linear` | 移動の[緩急](bang-moveasync.note.md#緩急)。\[2.9.45\] |

## 基準の選び方

`--base=`には、次のどれかを書く。

- **screen**: キャラクターがいまいるモニタの作業領域（タスクバーなどを除いた部分）。省略時はこれになる。
- **primaryscreen**: メインモニタの作業領域。
- **me**: 動かすキャラクター自身のいまの位置。いまの位置からの移動量で指定したいときに使う。
- **番号**: `0`・`1`などの番号で指定したスコープ（`\0`・`\1`・`\p[2]`などの数）のキャラクター。
- **本体側名/番号**: 本体側名（`\0`の名前）で指定した他のゴーストの、その番号のスコープのキャラクター。
- **global**: システムの座標。原点は常に`0,0`（Windowsではメインモニタの左上）で、`--base-offset=`の指定は使われない。

![基準の4つの指定。青い丸が、--base-offset=を省略したときの原点（基準の左上）](../../../assets/image/move-base.svg)

## 点の選び方

`--base-offset=`と`--move-offset=`は、どちらも`X基準.Y基準`の形で、矩形の中の点を選ぶ。サーフェスの矩形は、画像の透明な部分も含む。

- **X基準**: `left`（左端）、`center`（中央）、`right`（右端）、`base`（基準位置）
- **Y基準**: `top`（上端）、`center`（中央）、`bottom`（下端）、`base`（基準位置）

`base`は、surfaces.txtの[point.basepos](../../../descript/shell-surfaces/surface-brace/point.basepos.x.md)で決まるキャラクターの基準位置。画面が基準のとき（`screen`・`primaryscreen`）は、`center`と同じになる。

![left・center・rightとtop・center・bottomの組み合わせで9つの点、baseで基準位置を選べる](../../../assets/image/move-point.svg)

`--X=`・`--Y=`が同じでも、`--move-offset=`によって置かれる位置が変わる。

![同じ点に対して、--move-offset=で選んだサーフェスの点が重なるように置かれる](../../../assets/image/move-offset.svg)

## オプションの種類

`--option=`に書く。複数指定するときは、`--option=`を繰り返す。

- **ignore-sticky-window**: [`\![set,sticky-window]`](bang-set-sticky-window-ID-ID.md)での連携設定を無視して、単独で動かす。省略時は、連携しているキャラクターも一緒に動く。
- **force-overlap-events**: この移動が動いている間だけ、利用者設定（ghost.nomikire・ghost.nokasanari）で止められていても、[OnOverlap](../../shiori-event/overlap/OnOverlap.md)・[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)・[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)・[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)を、動かしているゴーストに限って発生させる（`#kasanari`・`#mikire`の自動再生とプロパティは設定どおり）。移動が終わると設定どおりに戻る。省略時は、利用者設定に従う。\[2.9.45\]

## 完了イベント

`--event=`でIDを付けると、移動が終わったときに[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)が発生する。IDが`On`で始まるときは、そのIDをイベント名にする。\[2.9.45\]

`\![move]`にも付けられ、その場合はイベントの処理が終わってからスクリプトが再開する（応答のスクリプトは再生されない）。

## 緩急

`--ease=`には、次のどれかを書く。

- **linear**: 等速。省略時はこれになる。
- **in**: 加速（だんだん速く）。
- **out**: 減速（だんだん遅く）。
- **inout**: 加速して減速。

![--ease=の4つの動き。linearは等速、inは加速、outは減速、inoutは加速して減速](../../../assets/image/move-ease.svg)

## 移動中の見切れ・重なり

`\![move]`・`\![moveasync]`が動いている間は、見切れ・重なりのイベント（[OnOverlap](../../shiori-event/overlap/OnOverlap.md)など）が約100ミリ秒周期で判定される（動いていないときは約2秒周期）。応答のスクリプトの`\![moveasync,cancel]`で、移動を止められる。止まる位置は、判定の周期ぶんずれる。\[2.9.45\]

同期の`\![move]`で止まっている最中でも、これらのイベントは発生し、応答のスクリプトは通常のイベントと同じに再生される（再生中のスクリプトは中断される）。移動中にスクリプトを続けさせたいときは`\![moveasync]`を使う。

## 旧仕様の書き方

SSP 2.3.84以前は、引数を次の順に並べて書いていた。いまのSSPでも使える。

`\![move,X座標,Y座標,移動時間,基準,基準の中の点,サーフェスの中の点]`

- 移動時間以降は、後ろから順に省略できる。省略時の値は、名前つきの書き方と同じ。
- `--option=`・`--event=`・`--ease=`は使えない。
- 名前つきの引数と混ぜて書くと、順番で書いたほうはすべて無視される。

次の2つは同じ意味になる。

```sakurascript
\![move,80,-400,2500,screen,left.bottom,left.top]
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]
```
