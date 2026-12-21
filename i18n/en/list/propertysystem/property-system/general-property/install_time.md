# install_time

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The date and time when the target was installed, in year,month,day,hour,minute,second format (local time).<br />
Returns the earlier of the target folder's creation time and the installation time recorded by SSP. If neither is known, the value is 0,0,0,0,0,0.

**対応:** SSP

## Available paths

- **Ghost information**: `currentghost.install_time` / `ghostlist.current.install_time` / `ghostlist(Emily/Phase4.5).install_time` / `ghostlist.index(0).install_time` / `activeghostlist.current.install_time` / `activeghostlist(Emily/Phase4.5).install_time` / `activeghostlist.index(0).install_time` / `history.ghost(Emily/Phase4.5).install_time` / `history.ghost.index(0).install_time`
- **Shell information**: `currentghost.shelllist.current.install_time` / `currentghost.shelllist(master).install_time` / `currentghost.shelllist.index(0).install_time`
- **Balloon information**: `currentghost.balloon.install_time` / `balloonlist(バルーン名).install_time` / `balloonlist.index(0).install_time` / `history.balloon(バルーン名).install_time` / `history.balloon.index(0).install_time`
- **Headline information**: `headlinelist(ヘッドライン名).install_time` / `headlinelist.index(0).install_time` / `history.headline(ヘッドライン名).install_time` / `history.headline.index(0).install_time`
- **Plugin information**: `pluginlist(プラグイン名).install_time` / `pluginlist.index(0).install_time` / `history.plugin(プラグイン名).install_time` / `history.plugin.index(0).install_time`
