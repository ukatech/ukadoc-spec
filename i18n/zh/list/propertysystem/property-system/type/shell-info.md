# Shell 信息

**カテゴリ:** 属性系统 \> 类型

一个 shell 的信息。对象是当前 ghost 的 shell。

## 指定对象

| 写法 | 示例 | 指向的对象 |
|---|---|---|
| [currentghost.shelllist(shell 名称/路径)](../currentghost.shelllist.md) | `currentghost.shelllist(master).name` | 名称等相匹配的 shell |
| [currentghost.shelllist.index(ID)](../currentghost.shelllist.index-ID.md) | `currentghost.shelllist.index(0).name` | 列表中 ID 位置的 shell |
| [currentghost.shelllist.current](../currentghost.shelllist.current.md) | `currentghost.shelllist.current.name` | 当前 shell |

ID 从0开始。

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
| [metainfo](../general-property/metainfo.md) | descript.txt中的metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt中的githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt中的uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 列表中的位置 |
| [sakuraname](../general-property/sakuraname.md) | shell 的descript.txt中记载的本体侧名称 |
| [keroname](../general-property/keroname.md) | shell 的descript.txt中记载的搭档侧名称 |
| [menu](../general-property/menu.md) | 在 shell 切换菜单中的隐藏状态。*\[SET有效\]* |
