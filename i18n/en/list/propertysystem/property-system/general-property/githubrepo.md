# githubrepo

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The value of [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) in the target descript.txt (the GitHub project URL). Returns the string as written.<br />
Because the value is read from descript.txt, it is available when the ghost and balloon lists are loaded (it is not loaded lazily).<br />
Retrieval fails if it is not specified in descript.txt.

**対応:** SSP 2.9.35

## Available paths

- **Ghost information**: `currentghost.githubrepo` / `ghostlist.current.githubrepo` / `ghostlist(Emily/Phase4.5).githubrepo` / `ghostlist.index(0).githubrepo` / `activeghostlist.current.githubrepo` / `activeghostlist(Emily/Phase4.5).githubrepo` / `activeghostlist.index(0).githubrepo` / `history.ghost(Emily/Phase4.5).githubrepo` / `history.ghost.index(0).githubrepo`
- **Shell information**: `currentghost.shelllist.current.githubrepo` / `currentghost.shelllist(master).githubrepo` / `currentghost.shelllist.index(0).githubrepo`
- **Balloon information**: `currentghost.balloon.githubrepo` / `balloonlist(バルーン名).githubrepo` / `balloonlist.index(0).githubrepo` / `history.balloon(バルーン名).githubrepo` / `history.balloon.index(0).githubrepo`
- **Headline information**: `headlinelist(ヘッドライン名).githubrepo` / `headlinelist.index(0).githubrepo` / `history.headline(ヘッドライン名).githubrepo` / `history.headline.index(0).githubrepo`
- **Plugin information**: `pluginlist(プラグイン名).githubrepo` / `pluginlist.index(0).githubrepo` / `history.plugin(プラグイン名).githubrepo` / `history.plugin.index(0).githubrepo`
