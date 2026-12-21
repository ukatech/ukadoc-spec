# install_time

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

安裝目標的日期和時間。格式為年,月,日,時,分,秒（本地時間）。<br />
回傳目標資料夾的建立時間與 SSP 記錄的安裝時間之中較早的時間。若兩者皆不明，則為 0,0,0,0,0,0。

**対応:** SSP

## 可用的路徑

- **Ghost 資訊**: `currentghost.install_time` / `ghostlist.current.install_time` / `ghostlist(Emily/Phase4.5).install_time` / `ghostlist.index(0).install_time` / `activeghostlist.current.install_time` / `activeghostlist(Emily/Phase4.5).install_time` / `activeghostlist.index(0).install_time` / `history.ghost(Emily/Phase4.5).install_time` / `history.ghost.index(0).install_time`
- **Shell 資訊**: `currentghost.shelllist.current.install_time` / `currentghost.shelllist(master).install_time` / `currentghost.shelllist.index(0).install_time`
- **Balloon 資訊**: `currentghost.balloon.install_time` / `balloonlist(バルーン名).install_time` / `balloonlist.index(0).install_time` / `history.balloon(バルーン名).install_time` / `history.balloon.index(0).install_time`
- **Headline 資訊**: `headlinelist(ヘッドライン名).install_time` / `headlinelist.index(0).install_time` / `history.headline(ヘッドライン名).install_time` / `history.headline.index(0).install_time`
- **Plugin 資訊**: `pluginlist(プラグイン名).install_time` / `pluginlist.index(0).install_time` / `history.plugin(プラグイン名).install_time` / `history.plugin.index(0).install_time`
