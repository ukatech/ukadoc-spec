# 属性系统

## 概述

属性系统是一种让 ghost 访问并读写 baseware 运行期间保存的各种参数的机制。

- [参考：CROW 测试项目资料](http://crow.aqrs.jp/devtest.html)

## 属性名的写法

`currentghost.name`表示当前 ghost 的名称。前半部分的`currentghost`是对象（当前 ghost），后半部分的`name`是要获取的内容（名称），两者用`.`连接。

本页将对象的种类称为“类型”。对于同一类型的对象，即使指定方式不同，后半部分也可以使用相同的属性名。例如，`ghostlist(Emily/Phase4.5)`也指向一个 ghost，因此可以写成`ghostlist(Emily/Phase4.5).name`。

| 类型 | 指定对象的写法示例 | 添加属性名的示例 |
|---|---|---|
| [Ghost 信息](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 信息](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 信息](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 信息](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 信息](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [显示器信息](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率信息](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |

`index(ID)`和`scope(ID)`中的 ID 以及`index(順位)`中的排名都是从 0 开始的编号。标为`汎用プロパティ名`的部分应填写[通用属性名](general-property/index.md)列表中的名称。

### 常用属性

| 要获取的内容 | 属性名 |
|---|---|
| 当前 ghost 的名称 | `currentghost.name` |
| 当前 ghost 的主体侧名称 | `currentghost.sakuraname` |
| 当前 ghost 的搭档侧名称 | `currentghost.keroname` |
| 当前 shell 的名称 | `currentghost.shelllist.current.name` |
| 当前 balloon 的名称 | `currentghost.balloon.name` |
| 主体侧显示的 surface 的 ID | `currentghost.scope(0).surface.num` |
| 当前 ghost 的状态（SHIORI Status 头） | `currentghost.status` |
| 已安装的 ghost 数量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 記述例

使用属性系统有两种方法：环境变量和普通标签。<br />
另请分别参阅 Sakura Script 及环境变量中的属性系统条目。

- **[%property\[属性名\]](../../sakura-script/environment-variable/pct-property.md)**: 作为环境变量引用属性并嵌入其值。<br />
  用于直接显示值的情况。<br />
  以下示例在当前位置嵌入（显示）baseware 的名称和版本。

  ```
  %property[baseware.name] ver,%property[baseware.version]
  ```

- **[`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md)**: 通过 Sakura Script 标签触发任意名称的 SHIORI Event，并通过其 Reference 获取属性。<br />
  用于希望 SHIORI 根据属性执行操作的情况。<br />
  以下示例触发 ID 为“OnGetSakuraName”的 SHIORI Event，并在其 reference0 中通知 ghost“Emily/Phase4.5”的搭档侧名称（Teddy）。

  ```
  \![get,property,OnGetSakuraName,ghostlist(Emily/Phase4.5).keroname]
  ```

- **[`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md)**: 通过 Sakura Script 标签改写属性。<br />
  并非所有属性都允许写入，但本页标有*\[SET有效\]*的项目可以通过此方式操作。<br />
  以下示例将 shell“ULTIMATE FORM”从 owner draw 菜单的 shell 切换菜单中隐藏。

  ```
  \![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
  ```
