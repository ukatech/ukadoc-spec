# githubrepo

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象の descript.txt に書かれた [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) の値(GitHub プロジェクトの URL)。書かれた文字列をそのまま返す。<br />
descript.txt から読む値なので、ゴースト・バルーンの一覧を読み込んだ時点で取得できる(遅延読みではない)。<br />
descript.txt に書かれていないときは、取得に失敗する。

**対応:** SSP 2.9.35

## 使えるパス

- **ゴースト情報**: `currentghost.githubrepo` / `ghostlist.current.githubrepo` / `ghostlist(Emily/Phase4.5).githubrepo` / `ghostlist.index(0).githubrepo` / `activeghostlist.current.githubrepo` / `activeghostlist(Emily/Phase4.5).githubrepo` / `activeghostlist.index(0).githubrepo` / `history.ghost(Emily/Phase4.5).githubrepo` / `history.ghost.index(0).githubrepo`
- **シェル情報**: `currentghost.shelllist.current.githubrepo` / `currentghost.shelllist(master).githubrepo` / `currentghost.shelllist.index(0).githubrepo`
- **バルーン情報**: `currentghost.balloon.githubrepo` / `balloonlist(バルーン名).githubrepo` / `balloonlist.index(0).githubrepo` / `history.balloon(バルーン名).githubrepo` / `history.balloon.index(0).githubrepo`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).githubrepo` / `headlinelist.index(0).githubrepo` / `history.headline(ヘッドライン名).githubrepo` / `history.headline.index(0).githubrepo`
- **プラグイン情報**: `pluginlist(プラグイン名).githubrepo` / `pluginlist.index(0).githubrepo` / `history.plugin(プラグイン名).githubrepo` / `history.plugin.index(0).githubrepo`
