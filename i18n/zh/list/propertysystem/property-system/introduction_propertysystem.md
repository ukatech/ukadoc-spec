# 属性系统

## 概述

属性系统是一种让 ghost 读取和修改 baseware 运行时持有的各种参数的机制。ghost 名称、当前显示的 surface ID、操作系统信息等都通过 `currentghost.name` 这样的“属性名”指定。

![ghost 读取和修改 baseware 持有的信息。具体信息由属性名指定](../../../assets/image/property-overview.svg)

属性名的写法类似于编程语言 Delphi 的属性。正如 Delphi 中用 `Screen.Monitors[0].Width` 这样以 `.` 连接的写法指定值一样，这里写作 `system.monitor.index(0).rect`。即使不了解 Delphi，也可以仅凭以下说明使用。

- [参考：CROW 测试项目资料](http://crow.aqrs.jp/devtest.html)

## 用法

根据目的，从以下三种方法中选择。

| 目的 | 写法 |
|---|---|
| 直接显示值 | [%property\[属性名\]](../../sakura-script/environment-variable/pct-property.md) |
| 在 SHIORI 中接收值，用于判断或计算 | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| 修改值 | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

以下示例中，当前 ghost 为“Emily/Phase4.5”（本体侧名称为 Emily，搭档侧名称为 Teddy）。

### 显示值

在脚本中写入 `%property[プロパティ名]`，该部分就会被替换为对应的值。

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![写有 %property\[currentghost.sakuraname\] 的部分被替换为 Emily，显示“我是 Emily。”](../../../assets/image/property-embed.svg)

### 在 SHIORI 中接收值

执行 `\![get,property,イベント名,プロパティ名]` 后，会触发指定名称的 SHIORI 事件，值放在其 Reference0 中。事件名可以自由指定。

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![依次执行脚本、获取值、触发 OnGetKeroName 事件、返回响应脚本](../../../assets/image/property-get.svg)

在此示例中，`OnGetKeroName` 的 Reference0 为 `Teddy`。在 SHIORI 侧编写 `OnGetKeroName` 的处理，返回使用接收到的值的脚本。<br />
用 `,` 分隔并列出多个属性名时，值会依次放入 Reference0、Reference1、……。

### 修改值

使用 `\![set,property,プロパティ名,値]` 修改值。只有说明中标有 *\[SET有效\]* 的属性可以修改。

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![执行前 shell 菜单中列有 master 和 ULTIMATE FORM，执行后不再显示 ULTIMATE FORM](../../../assets/image/property-set.svg)

在此示例中，将 shell“ULTIMATE FORM”从 owner draw 菜单的 shell 切换菜单中隐藏。

## 常用属性

| 要获取的内容 | 属性名 |
|---|---|
| 当前 ghost 的名称 | `currentghost.name` |
| 当前 ghost 的本体侧名称 | `currentghost.sakuraname` |
| 当前 ghost 的搭档侧名称 | `currentghost.keroname` |
| 当前 shell 的名称 | `currentghost.shelllist.current.name` |
| 当前 balloon 的名称 | `currentghost.balloon.name` |
| 本体侧显示的 surface ID | `currentghost.scope(0).surface.num` |
| 当前 ghost 的状态（SHIORI Status 头） | `currentghost.status` |
| 已安装的 ghost 数量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 属性名的写法

### 连接对象和内容

前半部分写对象（哪个对象），后半部分写要获取的内容（获取什么），用 `.` 连接。

![currentghost.name 表示当前 ghost 的名称，ghostlist(Emily/Phase4.5).name 表示 Emily/Phase4.5 的名称](../../../assets/image/property-name.svg)

在写作 `currentghost.汎用プロパティ名` 的条目中，`汎用プロパティ名` 不应原样填写，而应替换为[通用属性名](general-property/index.md)列表中的名称。

### 从左往右读取长名称

即使 `.` 增多，读取方式也相同：从左往右依次缩小对象范围。

![currentghost.scope(0).surface.num 依次表示当前 ghost、本体侧、surface、ID](../../../assets/image/property-path.svg)

`scope(ID)` 中的 ID 是角色编号，0 表示本体侧，1 表示搭档侧，2 及以后表示其他角色。它们与屏幕上显示的内容对应如下。

![屏幕上的本体侧、balloon、显示器与读取各自信息的属性名之间的对应关系](../../../assets/image/property-screen.svg)

### 从列表中选择

从 ghost 或 balloon 等列表中按名称或编号选择一个。像 `ghostlist(名前)` 这样直接接括号可按名称选择，写作 `ghostlist.index(番号)` 可按编号选择。编号从 0 开始。

![ghostlist、activeghostlist、history.ghost 三个列表。即使是同一个 ghost，在不同列表中的编号也可能不同](../../../assets/image/property-list.svg)

图中的 ghost 排列仅为示例。可使用 `ghostlist.count` 这样的 `count` 获取数量。

### 类型

“类型”是指对象的种类，包括 ghost、shell、balloon、显示器等。属性名的后半部分可以写什么，取决于这个种类。

可以想象有预设填写栏目的表单。ghost 用的表单有“搭档侧名称”一栏，而 balloon 用的表单没有。栏目名称相当于属性名，表单种类相当于类型。无法获取表单中不存在的栏目的值。

![Ghost 信息有 keroname 栏目，但 Balloon 信息没有。显示器信息连 name 栏目也没有](../../../assets/image/property-type-card.svg)

图中只列出了部分栏目。从下表打开各类型的页面即可查看全部栏目。

#### 写法不同，同种类型也相同

无论将当前 ghost 写作 `currentghost`，还是按名称选择并写作 `ghostlist(Emily/Phase4.5)`，两者指的都是 ghost。由于类型相同，后面可附加的属性名也相同。

![currentghost、ghostlist(Emily/Phase4.5)、activeghostlist.index(0) 都是 Ghost 信息，可以附加 name、craftmanw、sakuraname、keroname](../../../assets/image/property-type-same.svg)

但也有一些信息只有运行中的 ghost 才能获取，例如当前显示的 surface ID。[Ghost 信息](type/ghost-info.md)页面将这两类信息分开列出。

#### 类型有时会在中途改变

`currentghost` 是 ghost，但 `currentghost.balloon` 是“当前 ghost 使用的 balloon”，因此类型为 Balloon 信息。即使以 `currentghost` 开头，类型也不一定是 Ghost 信息。应从左往右读取，根据最终指向的内容判断。

![currentghost 是 Ghost 信息，currentghost.balloon 是 Balloon 信息，currentghost.shelllist.current 是 Shell 信息，currentghost.scope(0).currentmonitor 是显示器信息](../../../assets/image/property-type-change.svg)

#### 根据类型查找属性名

确定想了解的内容后，可以按以下顺序组合属性名。

![从 Balloon 信息页面选择对象 currentghost.balloon 和属性名 craftmanw，连接成 currentghost.balloon.craftmanw](../../../assets/image/property-type-find.svg)

类型共有以下 7 种。也有一些属性可以像 `system.year` 和 `baseware.version` 一样，不考虑类型而直接填写。

| 类型 | 指定对象的写法示例 | 附加属性名的示例 |
|---|---|---|
| [Ghost 信息](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 信息](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 信息](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 信息](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 信息](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [显示器信息](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率信息](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
