# update_time

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The target's update time, in year,month,day,hour,minute,second format (local time). If no record exists, the value is 0,0,0,0,0,0.

**対応:** SSP

## Available paths

- **Ghost information**: `currentghost.update_time` / `ghostlist.current.update_time` / `ghostlist(Emily/Phase4.5).update_time` / `ghostlist.index(0).update_time` / `activeghostlist.current.update_time` / `activeghostlist(Emily/Phase4.5).update_time` / `activeghostlist.index(0).update_time` / `history.ghost(Emily/Phase4.5).update_time` / `history.ghost.index(0).update_time`
- **Shell information**: `currentghost.shelllist.current.update_time` / `currentghost.shelllist(master).update_time` / `currentghost.shelllist.index(0).update_time`
- **Balloon information**: `currentghost.balloon.update_time` / `balloonlist(バルーン名).update_time` / `balloonlist.index(0).update_time` / `history.balloon(バルーン名).update_time` / `history.balloon.index(0).update_time`
- **Headline information**: `headlinelist(ヘッドライン名).update_time` / `headlinelist.index(0).update_time` / `history.headline(ヘッドライン名).update_time` / `history.headline.index(0).update_time`
- **Plugin information**: `pluginlist(プラグイン名).update_time` / `pluginlist.index(0).update_time` / `history.plugin(プラグイン名).update_time` / `history.plugin.index(0).update_time`
