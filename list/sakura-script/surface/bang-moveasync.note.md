# `\![move]`、`\![moveasync]`について

新仕様：(SSP 2.3.85以降)

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

どれも省略可能。また、順番が変わっても良い。指定名の大文字・小文字は無視される(たとえば--x=10と書いてもよい)

旧仕様：

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

移動時間以降は省略可能。

*X座標、Y座標*は目的の座標を指定。<br />
負の値も指定可能。<br />
どちらかを省略するか、"fix"と指定した場合は、その座標を保持する。<br />
省略時は"fix"

*移動時間*はミリ秒単位。<br />
移動時間を省略、もしくは0を指定した場合は瞬時に移動。<br />
省略時0

*基準位置*は、移動の基準(相対座標の原点)とするキャラクターなど。<br />
指定方法は以下。<br />
省略時screen

- **screen**: 現在キャラクターウィンドウがあるモニタの左上を原点とした座標。初期値
- **primaryscreen**: メインモニタ(ID=1)の左上を原点とした座標。
- **ID**: 0,1等で指定したID番スコープ(`\0`,`\1`,`\p[2]`などの数に相当)のキャラクターとの相対座標
- **本体側名/ID**: 本体側名(sakura名,`\0`名)で指定した他のゴーストの、ID番スコープのキャラクターとの相対座標
- **me**: 移動するキャラクター自身との相対座標
- **primaryscreen**: 主モニター左上を原点とした座標
- **global**: システム座標系(windowsの場合primaryscreenと同じ)

*基準とするキャラ基準位置*は、移動基準にキャラクターやscreenを指定した場合に、そのどこを原点とするかを指定する。<br />
X基準.Y基準、という形で指定し、それぞれ<br />
X基準：left,right,base,center<br />
Y基準：top,bottom,base,center<br />
の4つの指定を組み合わせ、right.base、などのように記述する。<br />
なお、baseはsurfaces.txt内のpoint.basepos指定に従う。<br />
省略時left.top

screen指定の場合はbase、global指定の場合はright,bottom,centerが利用できない。

*動かすキャラ基準位置*は、基準とするキャラ基準位置と同じように指定する。

*オプション*は複数回指定できる。指定方法は以下。新仕様の書式のみ指定可能。

- **ignore-sticky-window**: `\![set,sticky-window]`での連携設定を無視して単独で動かす
- **force-overlap-events**: この移動が動いている間だけ、利用者設定（ghost.nomikire・ghost.nokasanari）で止められていても、[OnOverlap](../../shiori-event/overlap/OnOverlap.md)・[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)・[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)・[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)を、動かしているゴーストに限って発生させる（`#kasanari`・`#mikire`の自動再生とプロパティは設定どおり）。移動が終わると設定どおりに戻る。\[2.9.45\]

*イベントID*（`--event=ID`。`--async=ID`も同じ意味）を付けると、移動が終わったときに[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)が発生する。IDが`On`で始まるときは、そのIDをイベント名にする。付けなければ発生しない。`\![move]`（同期）にも付けられ、その場合はイベントの処理が終わってからスクリプトが再開する（応答のスクリプトは再生されない）。\[2.9.45\]

*緩急*（`--ease=`）は、移動に緩急を付ける指定。省略時は`linear`。\[2.9.45\]

- **linear**: 等速。従来の動き
- **in**: 加速（だんだん速く）
- **out**: 減速（だんだん遅く）
- **inout**: 加速して減速

*移動中の見切れ・重なり*：`\![move]`・`\![moveasync]`が動いている間は、見切れ・重なりのイベント（[OnOverlap](../../shiori-event/overlap/OnOverlap.md)など）が約100ミリ秒周期で判定される（動いていないときは約2秒周期）。応答のスクリプトの`\![moveasync,cancel]`で、移動を止められる。止まる位置は、判定の周期ぶんずれる。\[2.9.45\]<br />
同期の`\![move]`で止まっている最中でも、これらのイベントは発生し、応答のスクリプトは通常のイベントと同じに再生される（再生中のスクリプトは中断される）。移動中にスクリプトを続けさせたいときは`\![moveasync]`を使う。
