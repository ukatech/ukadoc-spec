# metainfo

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The value of [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) in the target descript.txt (the metainfo folder URL). Returns the string as written.<br />
Because the value is read from descript.txt, it is available when the ghost and balloon lists are loaded (it is not loaded lazily).<br />
Retrieval fails if it is not specified in descript.txt. Retrieval as `metainfo` also fails if only `githubrepo` is specified.

**対応:** SSP 2.9.35

## Available paths

- **Ghost information**: `currentghost.metainfo` / `ghostlist.current.metainfo` / `ghostlist(Emily/Phase4.5).metainfo` / `ghostlist.index(0).metainfo` / `activeghostlist.current.metainfo` / `activeghostlist(Emily/Phase4.5).metainfo` / `activeghostlist.index(0).metainfo` / `history.ghost(Emily/Phase4.5).metainfo` / `history.ghost.index(0).metainfo`
- **Shell information**: `currentghost.shelllist.current.metainfo` / `currentghost.shelllist(master).metainfo` / `currentghost.shelllist.index(0).metainfo`
- **Balloon information**: `currentghost.balloon.metainfo` / `balloonlist(バルーン名).metainfo` / `balloonlist.index(0).metainfo` / `history.balloon(バルーン名).metainfo` / `history.balloon.index(0).metainfo`
- **Headline information**: `headlinelist(ヘッドライン名).metainfo` / `headlinelist.index(0).metainfo` / `history.headline(ヘッドライン名).metainfo` / `history.headline.index(0).metainfo`
- **Plugin information**: `pluginlist(プラグイン名).metainfo` / `pluginlist.index(0).metainfo` / `history.plugin(プラグイン名).metainfo` / `history.plugin.index(0).metainfo`
