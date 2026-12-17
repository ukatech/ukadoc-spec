# system.recyclebin.(キー)

**カテゴリ:** プロパティシステム

ゴミ箱の状態。(キー)に入る文字列は以下の通り。

- **count**: 現在ゴミ箱に入っているファイルの数。10進の整数。
- **size**: 現在ゴミ箱に入っているファイルのサイズ。単位はバイト。10進の整数。

読むたびにゴミ箱を調べ直すのではなく、SSPが控えている最新の値を返す。ゴミ箱の中身はSSPが変化の通知を受けたときに更新されるので、通知が届くまでの短い間は、実際の状態と食い違うことがある。<br />
値は[OnRecycleBinStatusUpdate](../../shiori-event/os-state/OnRecycleBinStatusUpdate.md)のReference0・1と同じ。

**対応:** SSP
