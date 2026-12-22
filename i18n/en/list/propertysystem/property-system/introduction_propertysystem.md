# Property system

## Overview

The property system lets a ghost read and write various parameters held by the baseware while it is running. Information such as the ghost's name, the ID of the displayed surface, and OS information is specified by a property name such as `currentghost.name`.

![A ghost reads and writes information held by the baseware. The property name specifies which information.](../../../assets/image/property-overview.svg)

Property names are modeled after properties in the Delphi programming language. Just as Delphi specifies values using `.`-separated names such as `Screen.Monitors[0].Width`, the property system uses names such as `system.monitor.index(0).rect`. You can use it without knowing Delphi by following the explanation below.

- [Reference: CROW test item documentation](http://crow.aqrs.jp/devtest.html)

## Usage

Choose one of the following three methods according to what you want to do.

| Task | Syntax |
|---|---|
| Display a value directly | [%property\[property name\]](../../sakura-script/environment-variable/pct-property.md) |
| Receive a value in SHIORI and use it for tests or calculations | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| Change a value | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

In the following examples, the current ghost is “Emily/Phase4.5” (the main character is named Emily and the partner is named Teddy).

### Displaying a value

Write `%property[プロパティ名]` in a script to replace it with the value.

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![%property\[currentghost.sakuraname\] is replaced with Emily, displaying “I am Emily.”](../../../assets/image/property-embed.svg)

### Receiving a value in SHIORI

Running `\![get,property,イベント名,プロパティ名]` raises a SHIORI Event with the specified name, with the value in Reference0. You can choose any event name.

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![The sequence is script execution, value retrieval, the OnGetKeroName event, and the response script.](../../../assets/image/property-get.svg)

In this example, Reference0 of `OnGetKeroName` is `Teddy`. Implement a handler for `OnGetKeroName` on the SHIORI side and return a script that uses the received value.<br />
If multiple property names are separated by `,`, their values are placed in Reference0, Reference1, and so on, in order.

### Changing a value

Use `\![set,property,プロパティ名,値]` to change a value. Only properties marked *\[SET enabled\]* in their descriptions can be changed.

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![Before execution, master and ULTIMATE FORM appear in the shell menu; afterward, ULTIMATE FORM is not displayed.](../../../assets/image/property-set.svg)

In this example, the shell “ULTIMATE FORM” is hidden from the shell selection menu in the owner draw menu.

## Commonly used properties

| Information to retrieve | Property name |
|---|---|
| Name of the current ghost | `currentghost.name` |
| Name of the current ghost's main character | `currentghost.sakuraname` |
| Name of the current ghost's partner | `currentghost.keroname` |
| Name of the current shell | `currentghost.shelllist.current.name` |
| Name of the current balloon | `currentghost.balloon.name` |
| ID of the surface displayed for the main character | `currentghost.scope(0).surface.num` |
| Current ghost status (SHIORI Status header) | `currentghost.status` |
| Number of installed ghosts | `ghostlist.count` |
| Baseware version | `baseware.version` |

## Property name syntax

### Combining the target and the information

Write the target first and the information to retrieve second, joined by `.`.

![currentghost.name represents the current ghost's name; ghostlist(Emily/Phase4.5).name represents the name of Emily/Phase4.5.](../../../assets/image/property-name.svg)

For entries written like `currentghost.汎用プロパティ名`, replace `汎用プロパティ名` with a name from the [general property names](general-property/index.md) list rather than writing it literally.

### Reading long names from left to right

Even with more instances of `.`, read the name the same way, narrowing down the target from left to right.

![Read currentghost.scope(0).surface.num as the ID of the surface of the main character of the current ghost.](../../../assets/image/property-path.svg)

The ID in `scope(ID)` is the character number: 0 is the main character, 1 is the partner, and 2 and above are other characters. These correspond to what is displayed on screen as follows.

![The main character, balloon, and monitor on screen and the property names used to read their information.](../../../assets/image/property-screen.svg)

### Selecting from a list

Select an item from a list of ghosts, balloons, or similar objects by name or number. Append parentheses directly, as in `ghostlist(名前)`, to select by name, or use `ghostlist.index(番号)` to select by number. Numbers start at 0.

![The three lists ghostlist, activeghostlist, and history.ghost. The same ghost can have different numbers in different lists.](../../../assets/image/property-list.svg)

The ghost order in the diagram is only an example. Retrieve the number of entries using `count`, as in `ghostlist.count`.

### Type

This page calls the kind of target a “type”. Targets of the same type use the same property names in the second part, even if their targets are specified differently. For example, both `currentghost` and `ghostlist(Emily/Phase4.5)` refer to ghosts, so you can append `name` or `keroname` to either.<br />
The available property names are listed on the page for each type.

| Type | Example target syntax | Example with a property name |
|---|---|---|
| [Ghost information](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell information](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon information](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline information](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin information](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [Monitor information](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [Usage rate information](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
