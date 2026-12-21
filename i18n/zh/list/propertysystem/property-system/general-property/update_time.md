# update_time

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标的更新时间。格式为年,月,日,时,分,秒（本地时间）。没有记录时为 0,0,0,0,0,0。

**対応:** SSP

## 可用的路径

- **Ghost 信息**: `currentghost.update_time` / `ghostlist.current.update_time` / `ghostlist(Emily/Phase4.5).update_time` / `ghostlist.index(0).update_time` / `activeghostlist.current.update_time` / `activeghostlist(Emily/Phase4.5).update_time` / `activeghostlist.index(0).update_time` / `history.ghost(Emily/Phase4.5).update_time` / `history.ghost.index(0).update_time`
- **Shell 信息**: `currentghost.shelllist.current.update_time` / `currentghost.shelllist(master).update_time` / `currentghost.shelllist.index(0).update_time`
- **Balloon 信息**: `currentghost.balloon.update_time` / `balloonlist(バルーン名).update_time` / `balloonlist.index(0).update_time` / `history.balloon(バルーン名).update_time` / `history.balloon.index(0).update_time`
- **Headline 信息**: `headlinelist(ヘッドライン名).update_time` / `headlinelist.index(0).update_time` / `history.headline(ヘッドライン名).update_time` / `history.headline.index(0).update_time`
- **Plugin 信息**: `pluginlist(プラグイン名).update_time` / `pluginlist.index(0).update_time` / `history.plugin(プラグイン名).update_time` / `history.plugin.index(0).update_time`
