# Property system

## Overview

The property system allows ghosts to access, read, and write various parameters held by the baseware while it is running.

- [Reference: CROW test item documentation](http://crow.aqrs.jp/devtest.html)

## Property name syntax

`currentghost.name` represents the name of the current ghost. The first part, `currentghost`, specifies the target (the current ghost), and the second part, `name`, specifies the information to retrieve (the name). They are joined by `.`.

This page refers to the kind of target as its "type". Targets of the same type can use the same property names in the second part, even if they are specified differently. For example, `ghostlist(Emily/Phase4.5)` also refers to a ghost, so it can be written as `ghostlist(Emily/Phase4.5).name`.

| Type | Example target specifications | Example with property name |
|---|---|---|
| [Ghost information](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell information](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon information](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline information](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin information](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [Monitor information](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [Usage rate information](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |

The IDs in `index(ID)` and `scope(ID)` and the rank in `index(順位)` are zero-based numbers. Where `汎用プロパティ名` is shown, use a name from the [general property name](general-property/index.md) list.

### Commonly used properties

| Information to retrieve | Property name |
|---|---|
| Current ghost's name | `currentghost.name` |
| Current ghost's main character name | `currentghost.sakuraname` |
| Current ghost's partner character name | `currentghost.keroname` |
| Current shell's name | `currentghost.shelllist.current.name` |
| Current balloon's name | `currentghost.balloon.name` |
| ID of the surface displayed for the main character | `currentghost.scope(0).surface.num` |
| Current ghost's status (SHIORI Status header) | `currentghost.status` |
| Number of installed ghosts | `ghostlist.count` |
| Baseware version | `baseware.version` |

## 記述例

There are two ways to use the property system: environment variables and ordinary tags.<br />
See also the property system sections for Sakura Script and environment variables.

- **[%property\[property name\]](../../sakura-script/environment-variable/pct-property.md)**: References a property as an environment variable and embeds its value.<br />
  Use this to display the value as is.<br />
  The following embeds (displays) the baseware name and version in place.

  ```
  %property[baseware.name] ver,%property[baseware.version]
  ```

- **[`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md)**: Raises a SHIORI Event with an arbitrary name using a Sakura Script tag and retrieves the property through its Reference.<br />
  Use this to perform an action on the SHIORI side based on the property.<br />
  The following raises a SHIORI Event with the ID "OnGetSakuraName" and provides the partner character name (Teddy) of the ghost "Emily/Phase4.5" as its reference0.

  ```
  \![get,property,OnGetSakuraName,ghostlist(Emily/Phase4.5).keroname]
  ```

- **[`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md)**: Changes a property using a Sakura Script tag.<br />
  Not all properties are writable, but those marked *\[SET enabled\]* in this page's entries can be changed this way.<br />
  The following example hides the shell "ULTIMATE FORM" from the shell selection menu in the owner draw menu.

  ```
  \![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
  ```
