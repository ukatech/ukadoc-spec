# uuid_base

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The value of [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) in the target's descript.txt. Returns the string as written.<br />
Because the value is read from descript.txt, it is available when the ghost or balloon list is loaded (it is not loaded lazily).<br />
Retrieval fails if it is not specified in descript.txt.

**対応:** SSP 2.9.35

## Available paths

- **Ghost information**: `currentghost.uuid_base` / `ghostlist.current.uuid_base` / `ghostlist(Emily/Phase4.5).uuid_base` / `ghostlist.index(0).uuid_base` / `activeghostlist.current.uuid_base` / `activeghostlist(Emily/Phase4.5).uuid_base` / `activeghostlist.index(0).uuid_base` / `history.ghost(Emily/Phase4.5).uuid_base` / `history.ghost.index(0).uuid_base`
- **Shell information**: `currentghost.shelllist.current.uuid_base` / `currentghost.shelllist(master).uuid_base` / `currentghost.shelllist.index(0).uuid_base`
- **Balloon information**: `currentghost.balloon.uuid_base` / `balloonlist(バルーン名).uuid_base` / `balloonlist.index(0).uuid_base` / `history.balloon(バルーン名).uuid_base` / `history.balloon.index(0).uuid_base`
- **Headline information**: `headlinelist(ヘッドライン名).uuid_base` / `headlinelist.index(0).uuid_base` / `history.headline(ヘッドライン名).uuid_base` / `history.headline.index(0).uuid_base`
- **Plugin information**: `pluginlist(プラグイン名).uuid_base` / `pluginlist.index(0).uuid_base` / `history.plugin(プラグイン名).uuid_base` / `history.plugin.index(0).uuid_base`
