# install_time

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标的安装日期和时间。格式为年,月,日,时,分,秒（本地时间）。<br />
返回目标文件夹的创建日期和时间与 SSP 记录的安装日期和时间中较早的一个。如果两者都无法确定，则为 0,0,0,0,0,0。

**対応:** SSP

## 可用的路径

- **Ghost 信息**: `currentghost.install_time` / `ghostlist.current.install_time` / `ghostlist(Emily/Phase4.5).install_time` / `ghostlist.index(0).install_time` / `activeghostlist.current.install_time` / `activeghostlist(Emily/Phase4.5).install_time` / `activeghostlist.index(0).install_time` / `history.ghost(Emily/Phase4.5).install_time` / `history.ghost.index(0).install_time`
- **Shell 信息**: `currentghost.shelllist.current.install_time` / `currentghost.shelllist(master).install_time` / `currentghost.shelllist.index(0).install_time`
- **Balloon 信息**: `currentghost.balloon.install_time` / `balloonlist(バルーン名).install_time` / `balloonlist.index(0).install_time` / `history.balloon(バルーン名).install_time` / `history.balloon.index(0).install_time`
- **Headline 信息**: `headlinelist(ヘッドライン名).install_time` / `headlinelist.index(0).install_time` / `history.headline(ヘッドライン名).install_time` / `history.headline.index(0).install_time`
- **Plugin 信息**: `pluginlist(プラグイン名).install_time` / `pluginlist.index(0).install_time` / `history.plugin(プラグイン名).install_time` / `history.plugin.index(0).install_time`
