# OnMoveComplete

**カテゴリ:** サーフェスイベント

`\![move]`・`\![moveasync]`（SSTP の `EXECUTE MoveAsync` も同じ）に `--event=` か `--async=`（同じ意味）でIDを付けたとき、その移動が終わった際に発生。<br />
IDを付けなければ発生しない。<br />
移動の終わり（完了・中断）・終了時の位置・残りの移動量・経過時間が届く。<br />
IDが `On` で始まらないときは、この `OnMoveComplete` が発生し、IDはReference0に入る。IDが `On` で始まるときは、そのIDをイベント名として発生する（Reference0にはIDが入る）。<br />
着いたときも、途中で止められたときも、イベントは1本で、結果はReference2で区別する。

- **Reference0**: `--event=`・`--async=` で指定したID。
- **Reference1**: 動かしたキャラクターのスコープ番号。
- **Reference2**: 結果。`complete`（目的地に着いた。動かない移動・即時の移動もこれ）か `canceled`（`\![moveasync,cancel]`で止められた、同じ移動に置き換えられた、キャラクターのウインドウが無い、のいずれか）。
- **Reference3**: 終了時の位置X。動かしたキャラクターのサーフェス画像の外接枠の左端で、`--base=global` と同じ座標系。ウインドウが無いときは空。
- **Reference4**: 終了時の位置Y（同じく上端）。ウインドウが無いときは空。
- **Reference5**: 残り移動量X（ピクセル。符号つき。「元の目標 − 実際の位置」）。`complete` では0。ウインドウが無いときは空。
- **Reference6**: 残り移動量Y。
- **Reference7**: 移動を始めてからの経過ミリ秒。

`\![move]`（同期）では、このイベントの処理が終わってから、止まっていたスクリプトが再開する。イベントの処理で変数に記録した結果を、再開後のスクリプトが読める。ただし同期のときは通知として送られるので、応答のスクリプトは再生されない。<br />
`\![moveasync]` では、通常のイベントと同じに応答のスクリプトが再生される（着いたらしゃべらせられる）。<br />
ゴーストの終了・シェルの切り替えで移動が捨てられるときは、発生しない。

続きの移動は `--base=me`（動かすキャラクター自身との相対座標）で書ける。止まった位置から残りの距離をそのまま進めるなら、Reference5・Reference6を `--X=`・`--Y=` に入れる。壁に沿って滑らせるなら `--X=0` にして縦だけ進める。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\0\![moveasync,--X=1000,--Y=300,--base=global,--time=3000,--event=MV1]歩いて行く。
```

```
OnMoveComplete
{
	if reference0 == 'MV1' && reference2 == 'canceled' {
		'\0\![moveasync,--base=me,--X=' + reference5 + ',--Y=' + reference6 + ',--time=1000,--event=MV1]'
	}
}
```
