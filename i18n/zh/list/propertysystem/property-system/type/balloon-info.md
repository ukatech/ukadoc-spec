# Balloon 信息

**カテゴリ:** 属性系统 \> 类型

单个 balloon 的信息。

## 指定目标

| 写法 | 示例 | 指向的目标 |
|---|---|---|
| [currentghost.balloon](../currentghost.balloon.md) | `currentghost.balloon.name` | 当前 ghost 使用的 balloon |
| [balloonlist(バルーン名/パス)](../balloonlist.md) | `balloonlist(バルーン名).name` | 已安装的 balloon 中名称等匹配的项 |
| [balloonlist.index(ID)](../balloonlist.index-ID.md) | `balloonlist.index(0).name` | 已安装的 balloon 中 ID 对应的项 |
| [history.balloon(バルーン名/パス)](../history.balloon.md) | `history.balloon(バルーン名).name` | 最近使用的 balloon 中名称等匹配的项 |
| [history.balloon.index(ID)](../history.balloon.index-ID.md) | `history.balloon.index(0).name` | 最近使用的 balloon 中 ID 对应的项 |

ID 从 0 开始。

## 可获取的内容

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
| [metainfo](../general-property/metainfo.md) | descript.txt 中的 metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt 中的 githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt 中的 uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 列表中的位置 |
| [recommended.ghost.name](../general-property/recommended.ghost.name.md) | descript.txt 中的 recommended.ghost |
| [recommended.ghost.path](../general-property/recommended.ghost.path.md) | descript.txt 中的 recommended.ghost.path |

要获取正在显示的 balloon 的大小和位置，需在 `currentghost.balloon` 后指定 scope，例如 `currentghost.balloon.scope(0).validwidth`。无法通过 `balloonlist` 和 `history.balloon` 获取。
