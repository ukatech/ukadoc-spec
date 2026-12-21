# uuid_base

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象の descript.txt に書かれた [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) の値。書かれた文字列をそのまま返す。<br />
descript.txt から読む値なので、ゴースト・バルーンの一覧を読み込んだ時点で取得できる(遅延読みではない)。<br />
descript.txt に書かれていないときは、取得に失敗する。

**対応:** SSP 2.9.35

## 使えるパス

- **ゴースト情報**: `currentghost.uuid_base` / `ghostlist.current.uuid_base` / `ghostlist(Emily/Phase4.5).uuid_base` / `ghostlist.index(0).uuid_base` / `activeghostlist.current.uuid_base` / `activeghostlist(Emily/Phase4.5).uuid_base` / `activeghostlist.index(0).uuid_base` / `history.ghost(Emily/Phase4.5).uuid_base` / `history.ghost.index(0).uuid_base`
- **シェル情報**: `currentghost.shelllist.current.uuid_base` / `currentghost.shelllist(master).uuid_base` / `currentghost.shelllist.index(0).uuid_base`
- **バルーン情報**: `currentghost.balloon.uuid_base` / `balloonlist(バルーン名).uuid_base` / `balloonlist.index(0).uuid_base` / `history.balloon(バルーン名).uuid_base` / `history.balloon.index(0).uuid_base`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).uuid_base` / `headlinelist.index(0).uuid_base` / `history.headline(ヘッドライン名).uuid_base` / `history.headline.index(0).uuid_base`
- **プラグイン情報**: `pluginlist(プラグイン名).uuid_base` / `pluginlist.index(0).uuid_base` / `history.plugin(プラグイン名).uuid_base` / `history.plugin.index(0).uuid_base`
