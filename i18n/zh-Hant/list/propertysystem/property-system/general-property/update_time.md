# update_time

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

目標的更新時間。格式為年,月,日,時,分,秒（本地時間）。若無紀錄則為 0,0,0,0,0,0。

**対応:** SSP

## 可用的路徑

- **Ghost 資訊**: `currentghost.update_time` / `ghostlist.current.update_time` / `ghostlist(Emily/Phase4.5).update_time` / `ghostlist.index(0).update_time` / `activeghostlist.current.update_time` / `activeghostlist(Emily/Phase4.5).update_time` / `activeghostlist.index(0).update_time` / `history.ghost(Emily/Phase4.5).update_time` / `history.ghost.index(0).update_time`
- **Shell 資訊**: `currentghost.shelllist.current.update_time` / `currentghost.shelllist(master).update_time` / `currentghost.shelllist.index(0).update_time`
- **Balloon 資訊**: `currentghost.balloon.update_time` / `balloonlist(バルーン名).update_time` / `balloonlist.index(0).update_time` / `history.balloon(バルーン名).update_time` / `history.balloon.index(0).update_time`
- **Headline 資訊**: `headlinelist(ヘッドライン名).update_time` / `headlinelist.index(0).update_time` / `history.headline(ヘッドライン名).update_time` / `history.headline.index(0).update_time`
- **Plugin 資訊**: `pluginlist(プラグイン名).update_time` / `pluginlist.index(0).update_time` / `history.plugin(プラグイン名).update_time` / `history.plugin.index(0).update_time`
