# Plugin 信息

**カテゴリ:** 属性系统 \> 类型

一个 plugin 的信息。

## 指定对象

| 写法 | 示例 | 指向的对象 |
|---|---|---|
| [pluginlist(plugin 名称/路径/ID)](../pluginlist-ID.md) | `pluginlist(プラグイン名).name` | 已安装的 plugin 中名称等匹配的对象 |
| [pluginlist.index(ID)](../pluginlist.index-ID.md) | `pluginlist.index(0).name` | 已安装的 plugin 中第 ID 个对象 |
| [history.plugin(plugin 名称/路径/ID)](../history.plugin-ID.md) | `history.plugin(プラグイン名).name` | 最近使用的 plugin 中名称等匹配的对象 |
| [history.plugin.index(ID)](../history.plugin.index-ID.md) | `history.plugin.index(0).name` | 最近使用的 plugin 中第 ID 个对象 |

`index(ID)` 的 ID 是从 0 开始的列表位置。`pluginlist(プラグイン名/パス/ID)` 的 ID 是 plugin 的 descript.txt 中的 `id`。

## 可以获取的属性

| 属性名 | 内容 |
|---|---|
| [name](../general-property/name.md) | 名称 |
| [craftmanw](../general-property/craftmanw.md) | 作者名 |
| [craftmanurl](../general-property/craftmanurl.md) | 发布地址 URL |
| [path](../general-property/path.md) | 路径 |
| [thumbnail](../general-property/thumbnail.md) | 缩略图 |
| [update_result](../general-property/update_result.md) | 更新结果 |
| [update_time](../general-property/update_time.md) | 更新时间 |
| [install_time](../general-property/install_time.md) | 安装日期和时间 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txt 的 metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt 的 githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt 的 uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 在列表中的位置 |
| [id](../general-property/id.md) | descript.txt 的 id |
| [ext.扩展属性名](../pluginlist-ID-.ext.md) | plugin 自身拥有的扩展属性 |
