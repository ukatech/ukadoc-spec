# metainfo

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象の descript.txt に書かれた [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) の値(metainfo フォルダの URL)。書かれた文字列をそのまま返す。<br />
descript.txt から読む値なので、ゴースト・バルーンの一覧を読み込んだ時点で取得できる(遅延読みではない)。<br />
descript.txt に書かれていないときは、取得に失敗する。`githubrepo` だけが書かれているときも、`metainfo` としては取得に失敗する。

**対応:** SSP 2.9.35

## 使えるパス

- **ゴースト情報**: `currentghost.metainfo` / `ghostlist.current.metainfo` / `ghostlist(Emily/Phase4.5).metainfo` / `ghostlist.index(0).metainfo` / `activeghostlist.current.metainfo` / `activeghostlist(Emily/Phase4.5).metainfo` / `activeghostlist.index(0).metainfo` / `history.ghost(Emily/Phase4.5).metainfo` / `history.ghost.index(0).metainfo`
- **シェル情報**: `currentghost.shelllist.current.metainfo` / `currentghost.shelllist(master).metainfo` / `currentghost.shelllist.index(0).metainfo`
- **バルーン情報**: `currentghost.balloon.metainfo` / `balloonlist(バルーン名).metainfo` / `balloonlist.index(0).metainfo` / `history.balloon(バルーン名).metainfo` / `history.balloon.index(0).metainfo`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).metainfo` / `headlinelist.index(0).metainfo` / `history.headline(ヘッドライン名).metainfo` / `history.headline.index(0).metainfo`
- **プラグイン情報**: `pluginlist(プラグイン名).metainfo` / `pluginlist.index(0).metainfo` / `history.plugin(プラグイン名).metainfo` / `history.plugin.index(0).metainfo`
