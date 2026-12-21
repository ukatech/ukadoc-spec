# Ghost 信息

**カテゴリ:** 属性系统 \> 类型

一个 ghost 的信息。无论采用“指定对象”中的哪种写法，都可以在后面附加相同的属性名。

## 指定对象

| 写法 | 示例 | 指向的对象 |
|---|---|---|
| [currentghost](../currentghost.md) | `currentghost.name` | 当前 ghost |
| [ghostlist(ghost 名称/本体侧名称/路径)](../ghostlist.md) | `ghostlist(Emily/Phase4.5).name` | 已安装的 ghost 中名称等匹配的对象 |
| [ghostlist.index(ID)](../ghostlist.index-ID.md) | `ghostlist.index(0).name` | 已安装的 ghost 中第 ID 个对象 |
| [ghostlist.current](../ghostlist.current.md) | `ghostlist.current.name` | 当前 ghost |
| [activeghostlist(ghost 名称/本体侧名称/路径)](../activeghostlist.md) | `activeghostlist(Emily/Phase4.5).name` | 正在运行的 ghost 中名称等匹配的对象 |
| [activeghostlist.index(ID)](../activeghostlist.index-ID.md) | `activeghostlist.index(0).name` | 正在运行的 ghost 中第 ID 个对象 |
| [activeghostlist.current](../activeghostlist.current.md) | `activeghostlist.current.name` | 当前 ghost |
| [history.ghost(ghost 名称/路径)](../history.ghost.md) | `history.ghost(Emily/Phase4.5).name` | 最近使用的 ghost 中名称等匹配的对象 |
| [history.ghost.index(ID)](../history.ghost.index-ID.md) | `history.ghost.index(0).name` | 最近使用的 ghost 中第 ID 个对象 |

ID 从 0 开始。数量可通过 [ghostlist.count](../ghostlist.count.md)、[activeghostlist.count](../activeghostlist.count.md)、[history.ghost.count](../history.ghost.count.md) 获取。

## 随时可以获取的属性

| 属性名 | 内容 |
|---|---|
| [name](../general-property/name.md) | 名称 |
| [sakuraname](../general-property/sakuraname.md) | 本体侧的名称 |
| [keroname](../general-property/keroname.md) | 搭档侧的名称 |
| [craftmanw](../general-property/craftmanw.md) | 作者名 |
| [craftmanurl](../general-property/craftmanurl.md) | 发布地址 URL |
| [path](../general-property/path.md) | 路径 |
| [thumbnail](../general-property/thumbnail.md) | 缩略图 |
| [update_result](../general-property/update_result.md) | 更新结果 |
| [update_time](../general-property/update_time.md) | 更新时间 |
| [install_time](../general-property/install_time.md) | 安装日期和时间 |
| [firstboot_time](../general-property/firstboot_time.md) | 首次启动的日期和时间 |
| [lastboot_time](../general-property/lastboot_time.md) | 上次启动的日期和时间 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txt 的 metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt 的 githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt 的 uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 在列表中的位置 |
| [icon](../ghostlist-.icon.md) | 图标路径 |
| [recommended.balloon.name](../general-property/recommended.balloon.name.md) | descript.txt 的 recommended.balloon |
| [recommended.balloon.path](../general-property/recommended.balloon.path.md) | descript.txt 的 recommended.balloon.path |
| [recommended.balloon.forceupdate](../general-property/recommended.balloon.forceupdate.md) | descript.txt 的 recommended.balloon.forceupdate |
| [shiori.变量名](../general-property/shiori.md) | SHIORI 的变量（仅 CROW） |

## 仅能从运行中的 ghost 获取的属性

表中的示例使用 `currentghost`。如 `activeghostlist(Emily/Phase4.5).scope(0).surface.num` 所示，使用其他写法时，只要指定的 ghost 正在运行，也可以获取。若未运行，则获取失败。

| 属性名 | 示例 | 内容 |
|---|---|---|
| [status](../currentghost.status.md) | `currentghost.status` | 运行状态 |
| [username](../general-property/username.md) | `currentghost.username` | 对用户的称呼 |
| [scope.count](../currentghost.scope.count.md) | `currentghost.scope.count` | 有效的最大角色数 |
| [scope(ID).surface.num](../currentghost.scope-ID-.surface.num.md) | `currentghost.scope(0).surface.num` | surface ID |
| [scope(ID).x](../currentghost.scope-ID-.x.md)、[scope(ID).y](../currentghost.scope-ID-.y.md) | `currentghost.scope(0).x` | surface 的基准点坐标 |
| [scope(ID).rect](../currentghost.scope-ID-.rect.md) | `currentghost.scope(0).rect` | surface 的矩形坐标 |
| [scope(ID).name](../currentghost.scope-ID-.name.md) | `currentghost.scope(0).name` | 角色名称 |
| scope(ID).currentmonitor | `currentghost.scope(0).currentmonitor.work` | 显示所在显示器的[显示器信息](monitor-info.md) |
| shelllist | `currentghost.shelllist.current.name` | [Shell 信息](shell-info.md) |
| balloon | `currentghost.balloon.name` | 正在使用的 balloon 的 [Balloon 信息](balloon-info.md) |
| [balloon.scope(ID).validwidth](../currentghost.balloon.scope-ID-.validwidth.md)等 | `currentghost.balloon.scope(0).validwidth` | 正在显示的 balloon 的状态 |
| [mousecursor](../currentghost.mousecursor.md) | `currentghost.mousecursor` | 鼠标光标 |
| [sakura.bind.menu](../general-property/sakura.bind.menu.md)等 | `currentghost.sakura.bind.menu` | dressup 菜单的隐藏状态 |
| [seriko.surfacelist.all](../currentghost.seriko.surfacelist.all.md)等 | `currentghost.seriko.surfacelist.all` | surface 列表、光标和工具提示的定义等 |
| [sound](../currentghost.sound.md) | `currentghost.sound.index(0).name` | 所管理的媒体的信息 |
| [ext.扩展属性名](../activeghostlist-.ext.md) | `activeghostlist(Emily/Phase4.5).ext.拡張プロパティ名` | ghost 自身拥有的扩展属性 |

对于 *\[SET有效\]* 的属性，即使使用 `currentghost` 以外的写法，只要指定的 ghost 正在运行，也可以写入（`history.ghost` 除外）。<br />
在 SSP 2.9.52 及以前的版本中，即使用 `ghostlist(Emily/Phase4.5)` 等方式指定其他 ghost，也会写入执行脚本的 ghost。
