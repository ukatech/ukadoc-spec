# uuid_base

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标 descript.txt 中的 [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) 值。原样返回所填写的字符串。<br />
由于该值从 descript.txt 读取，因此加载 ghost、balloon 列表时即可获取（不是延迟读取）。<br />
如果 descript.txt 中未填写该值，则获取失败。

**対応:** SSP 2.9.35

## 可用的路径

- **Ghost 信息**: `currentghost.uuid_base` / `ghostlist.current.uuid_base` / `ghostlist(Emily/Phase4.5).uuid_base` / `ghostlist.index(0).uuid_base` / `activeghostlist.current.uuid_base` / `activeghostlist(Emily/Phase4.5).uuid_base` / `activeghostlist.index(0).uuid_base` / `history.ghost(Emily/Phase4.5).uuid_base` / `history.ghost.index(0).uuid_base`
- **Shell 信息**: `currentghost.shelllist.current.uuid_base` / `currentghost.shelllist(master).uuid_base` / `currentghost.shelllist.index(0).uuid_base`
- **Balloon 信息**: `currentghost.balloon.uuid_base` / `balloonlist(バルーン名).uuid_base` / `balloonlist.index(0).uuid_base` / `history.balloon(バルーン名).uuid_base` / `history.balloon.index(0).uuid_base`
- **Headline 信息**: `headlinelist(ヘッドライン名).uuid_base` / `headlinelist.index(0).uuid_base` / `history.headline(ヘッドライン名).uuid_base` / `history.headline.index(0).uuid_base`
- **Plugin 信息**: `pluginlist(プラグイン名).uuid_base` / `pluginlist.index(0).uuid_base` / `history.plugin(プラグイン名).uuid_base` / `history.plugin.index(0).uuid_base`
