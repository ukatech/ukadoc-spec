# 属性系统

## 概述

属性系统是一种让 ghost 访问并读写 baseware 运行期间所保存的各种参数的机制。ghost 的名称、当前显示的 surface 的 ID、OS 信息等，通过 `currentghost.name` 这样的“属性名”指定。

![ghost 读写 baseware 保存的信息。通过属性名指定读写哪项信息](../../../assets/image/property-overview.svg)

属性名的写法类似于编程语言 Delphi 的属性。与 Delphi 中用 `Screen.Monitors[0].Width` 这样以 `.` 连接的形式指定值一样，这里写作 `system.monitor.index(0).rect`。即使不了解 Delphi，也可以只根据以下说明使用。

- [参考：CROW 测试项目资料](http://crow.aqrs.jp/devtest.html)

## 用法

根据目的，从以下3种方法中选择。

| 目的 | 写法 |
|---|---|
| 直接显示值 | [%property\[属性名\]](../../sakura-script/environment-variable/pct-property.md) |
| 在 SHIORI 中接收值，用于判断或计算 | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| 修改值 | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

以下示例假设当前 ghost 为“Emily/Phase4.5”（本体侧的名称为 Emily，搭档侧的名称为 Teddy）。

### 显示值

在脚本中写入 `%property[プロパティ名]`，该部分就会被替换为对应的值。

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![写有 %property\[currentghost.sakuraname\] 的部分被替换为 Emily，显示“我是 Emily。”](../../../assets/image/property-embed.svg)

### 在 SHIORI 中接收值

执行 `\![get,property,イベント名,プロパティ名]` 后，会触发指定名称的 SHIORI Event，其 Reference0 中包含该值。事件名可以自由指定。

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![依次执行脚本、获取值、触发 OnGetKeroName 事件、返回响应脚本](../../../assets/image/property-get.svg)

在此示例中，`OnGetKeroName` 的 Reference0 为 `Teddy`。预先在 SHIORI 侧编写 `OnGetKeroName` 的处理，并返回使用接收到的值的脚本。<br />
用 `,` 分隔并列出多个属性名时，值会按顺序放入 Reference0、Reference1、……。

### 修改值

使用 `\![set,property,プロパティ名,値]` 修改值。只有说明中标有 *\[SET有效\]* 的属性可以修改。

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![执行前 shell 菜单中列有 master 和 ULTIMATE FORM，执行后不显示 ULTIMATE FORM](../../../assets/image/property-set.svg)

在此示例中，将 shell“ULTIMATE FORM”从 owner draw 菜单的 shell 切换菜单中隐藏。

## 常用属性

| 要获取的内容 | 属性名 |
|---|---|
| 当前 ghost 的名称 | `currentghost.name` |
| 当前 ghost 的本体侧名称 | `currentghost.sakuraname` |
| 当前 ghost 的搭档侧名称 | `currentghost.keroname` |
| 当前 shell 的名称 | `currentghost.shelllist.current.name` |
| 当前 balloon 的名称 | `currentghost.balloon.name` |
| 本体侧显示的 surface 的 ID | `currentghost.scope(0).surface.num` |
| 当前 ghost 的状态（SHIORI Status 头） | `currentghost.status` |
| 已安装的 ghost 数量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 属性名的写法

### 连接对象和内容

前半部分写对象（哪个），后半部分写要获取的内容（什么），用 `.` 连接。

![currentghost.name 表示当前 ghost 的名称，ghostlist(Emily/Phase4.5).name 表示 Emily/Phase4.5 的名称](../../../assets/image/property-name.svg)

对于写成 `currentghost.汎用プロパティ名` 的项目，其中的 `汎用プロパティ名` 不能照写，而要替换为[通用属性名](general-property/index.md)列表中的名称。

### 长名称从左向右读取

即使 `.` 增多，读法也相同：从左向右依次缩小对象范围。

![currentghost.scope(0).surface.num 依次读作当前 ghost 的、本体侧的、surface 的 ID](../../../assets/image/property-path.svg)

`scope(ID)` 中的 ID 是角色编号，0 表示本体侧，1 表示搭档侧，2 及以后表示其他角色。它们与屏幕上显示的内容对应如下。

![屏幕上的本体侧、balloon、显示器与读取各自信息的属性名之间的对应关系](../../../assets/image/property-screen.svg)

### 从列表中选择

从 ghost 或 balloon 等列表中，可以按名称或编号选择一个。像 `ghostlist(名前)` 这样直接接括号时按名称选择，写成 `ghostlist.index(番号)` 时按编号选择。编号从0开始。

![ghostlist、activeghostlist、history.ghost 三个列表。同一个 ghost 在不同列表中的编号也不同](../../../assets/image/property-list.svg)

图中 ghost 的排列仅为示例。可通过 `ghostlist.count` 这样的 `count` 获取条目数。

### 类型

本页将对象的种类称为“类型”。相同类型的对象，即使指定方式不同，后半部分也可以使用相同的属性名。例如 `currentghost` 和 `ghostlist(Emily/Phase4.5)` 都指向 ghost，因此两者后面都可以加上 `name` 或 `keroname`。<br />
可用属性名的列表按类型分别整理在各页面中。

| 类型 | 指定对象的写法示例 | 添加属性名的示例 |
|---|---|---|
| [Ghost 信息](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 信息](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 信息](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 信息](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 信息](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [显示器信息](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率信息](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
