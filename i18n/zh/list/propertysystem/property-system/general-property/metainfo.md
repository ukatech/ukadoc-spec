# metainfo

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标 descript.txt 中所写的 [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) 的值（metainfo 文件夹的 URL）。原样返回所写的字符串。<br />
由于该值从 descript.txt 读取，因此加载 ghost 和 balloon 列表时即可获取（并非延迟读取）。<br />
如果 descript.txt 中未写入该值，则获取失败。即使只写入了 `githubrepo`，获取 `metainfo` 仍会失败。

**対応:** SSP 2.9.35

## 可用的路径

- **Ghost 信息**: `currentghost.metainfo` / `ghostlist.current.metainfo` / `ghostlist(Emily/Phase4.5).metainfo` / `ghostlist.index(0).metainfo` / `activeghostlist.current.metainfo` / `activeghostlist(Emily/Phase4.5).metainfo` / `activeghostlist.index(0).metainfo` / `history.ghost(Emily/Phase4.5).metainfo` / `history.ghost.index(0).metainfo`
- **Shell 信息**: `currentghost.shelllist.current.metainfo` / `currentghost.shelllist(master).metainfo` / `currentghost.shelllist.index(0).metainfo`
- **Balloon 信息**: `currentghost.balloon.metainfo` / `balloonlist(バルーン名).metainfo` / `balloonlist.index(0).metainfo` / `history.balloon(バルーン名).metainfo` / `history.balloon.index(0).metainfo`
- **Headline 信息**: `headlinelist(ヘッドライン名).metainfo` / `headlinelist.index(0).metainfo` / `history.headline(ヘッドライン名).metainfo` / `history.headline.index(0).metainfo`
- **Plugin 信息**: `pluginlist(プラグイン名).metainfo` / `pluginlist.index(0).metainfo` / `history.plugin(プラグイン名).metainfo` / `history.plugin.index(0).metainfo`
