# githubrepo

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标 descript.txt 中所写的 [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) 的值（GitHub 项目的 URL）。原样返回所写的字符串。<br />
由于该值从 descript.txt 读取，因此加载 ghost 和 balloon 列表时即可获取（并非延迟读取）。<br />
如果 descript.txt 中未写入该值，则获取失败。

**対応:** SSP 2.9.35

## 可用的路径

- **Ghost 信息**: `currentghost.githubrepo` / `ghostlist.current.githubrepo` / `ghostlist(Emily/Phase4.5).githubrepo` / `ghostlist.index(0).githubrepo` / `activeghostlist.current.githubrepo` / `activeghostlist(Emily/Phase4.5).githubrepo` / `activeghostlist.index(0).githubrepo` / `history.ghost(Emily/Phase4.5).githubrepo` / `history.ghost.index(0).githubrepo`
- **Shell 信息**: `currentghost.shelllist.current.githubrepo` / `currentghost.shelllist(master).githubrepo` / `currentghost.shelllist.index(0).githubrepo`
- **Balloon 信息**: `currentghost.balloon.githubrepo` / `balloonlist(バルーン名).githubrepo` / `balloonlist.index(0).githubrepo` / `history.balloon(バルーン名).githubrepo` / `history.balloon.index(0).githubrepo`
- **Headline 信息**: `headlinelist(ヘッドライン名).githubrepo` / `headlinelist.index(0).githubrepo` / `history.headline(ヘッドライン名).githubrepo` / `history.headline.index(0).githubrepo`
- **Plugin 信息**: `pluginlist(プラグイン名).githubrepo` / `pluginlist.index(0).githubrepo` / `history.plugin(プラグイン名).githubrepo` / `history.plugin.index(0).githubrepo`
