# Property system

## Overview

The property system allows a ghost to read and write various parameters held by the baseware while it is running. A "property name" such as `currentghost.name` identifies the information to access, such as the ghost's name, the ID of the surface being displayed, or OS information.

![A ghost reads and writes information held by the baseware. The property name specifies which information to access.](../../../assets/image/property-overview.svg)

Property names use syntax similar to Delphi properties. Just as Delphi uses `.` to connect parts of a value specification, as in `Screen.Monitors[0].Width`, the property system uses names such as `system.monitor.index(0).rect`. You can use the property system without knowing Delphi by following the explanation below.

- [Reference: CROW test item documentation](http://crow.aqrs.jp/devtest.html)

## Usage

Choose one of the following three methods according to what you want to do.

| Task | Syntax |
|---|---|
| Display a value directly | [%property\[Property name\]](../../sakura-script/environment-variable/pct-property.md) |
| Receive a value in SHIORI for use in conditions or calculations | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| Change a value | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

In the following examples, the current ghost is "Emily/Phase4.5" (the main character's name is Emily and the partner's name is Teddy).

### Displaying a value

Write `%property[プロパティ名]` in a script to replace that part with the value.

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![The part written as %property\[currentghost.sakuraname\] is replaced with Emily, displaying "私はEmilyです。"](../../../assets/image/property-embed.svg)

### Receiving a value in SHIORI

Executing `\![get,property,イベント名,プロパティ名]` triggers a SHIORI Event with the specified name and places the value in its Reference0. You can choose any event name.

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![The sequence is script execution, value retrieval, the OnGetKeroName event, and the response script.](../../../assets/image/property-get.svg)

In this example, Reference0 of `OnGetKeroName` is `Teddy`. Implement a handler for `OnGetKeroName` in SHIORI and return a script that uses the received value.<br />
If multiple property names are separated by `,`, their values are placed in Reference0, Reference1, and so on, in order.

### Changing a value

Use `\![set,property,プロパティ名,値]` to change a value. Only properties marked *\[SET enabled\]* in their descriptions can be changed.

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![Before execution, master and ULTIMATE FORM appear in the shell menu; after execution, ULTIMATE FORM is not displayed.](../../../assets/image/property-set.svg)

In this example, the shell "ULTIMATE FORM" is hidden from the shell switching menu in the owner draw menu.

## Commonly used properties

| Information | Property name |
|---|---|
| Current ghost's name | `currentghost.name` |
| Current ghost's main character's name | `currentghost.sakuraname` |
| Current ghost's partner's name | `currentghost.keroname` |
| Current shell's name | `currentghost.shelllist.current.name` |
| Current balloon's name | `currentghost.balloon.name` |
| ID of the surface displayed for the main character | `currentghost.scope(0).surface.num` |
| Current ghost's status (SHIORI Status header) | `currentghost.status` |
| Number of installed ghosts | `ghostlist.count` |
| Baseware version | `baseware.version` |

## Property name syntax

### Connecting the target and the information

Write the target (which object) first, followed by the information to retrieve (what to get), and connect them with `.`.

![currentghost.name represents the current ghost's name, and ghostlist(Emily/Phase4.5).name represents the name of Emily/Phase4.5.](../../../assets/image/property-name.svg)

In entries written as `currentghost.汎用プロパティ名`, replace `汎用プロパティ名` with a name from the [general property names](general-property/index.md) list instead of writing it literally.

### Reading long names from left to right

Even with more occurrences of `.`, read the name the same way, narrowing down the target from left to right.

![currentghost.scope(0).surface.num is read as the ID of the surface of the main character of the current ghost.](../../../assets/image/property-path.svg)

The ID in `scope(ID)` is a character number: 0 refers to the main character, 1 to the partner, and 2 and above to other characters. These correspond to items on the screen as follows.

![The correspondence between the main character, balloon, and monitor on screen and the property names used to read their information.](../../../assets/image/property-screen.svg)

### Selecting from a list

Select one item from a list of ghosts, balloons, or similar objects by name or number. Append parentheses directly, as in `ghostlist(名前)`, to select by name, or write `ghostlist.index(番号)` to select by number. Numbers start at 0.

![The three lists ghostlist, activeghostlist, and history.ghost. The same ghost can have a different number in each list.](../../../assets/image/property-list.svg)

The order of ghosts in the diagram is an example. Use `count` to retrieve the number of items, as in `ghostlist.count`.

### Type

A "type" is the kind of object being accessed. Types include ghosts, shells, balloons, and monitors, and the type determines what can be written in the latter part of a property name.

Think of a form with predefined fields. A ghost form has a field for the partner's name, but a balloon form does not. Field names correspond to property names, and form kinds correspond to types. You cannot retrieve a value for a field that is not on the form.

![Ghost information has a keroname field, but Balloon information does not. Monitor information does not have a name field either.](../../../assets/image/property-type-card.svg)

The diagram shows only some of the fields. To see all fields, open the page for each type from the table below.

#### Different syntax, same type

Whether you write `currentghost` for the current ghost or select it by name with `ghostlist(Emily/Phase4.5)`, both refer to a ghost. Because the type is the same, the property names that can be appended are also the same.

![currentghost, ghostlist(Emily/Phase4.5), and activeghostlist.index(0) are all Ghost information, and name, craftmanw, sakuraname, and keroname can be appended to them.](../../../assets/image/property-type-same.svg)

However, some information, such as the ID of a displayed surface, can only be retrieved for a running ghost. The [Ghost information](type/ghost-info.md) page lists these separately.

#### The type can change along the way

`currentghost` is a ghost, but `currentghost.balloon` is the "balloon used by the current ghost", so its type is Balloon information. Even if a name starts with `currentghost`, its type is not necessarily Ghost information. Read from left to right and identify the type by what the complete name refers to.

![currentghost is Ghost information, currentghost.balloon is Balloon information, currentghost.shelllist.current is Shell information, and currentghost.scope(0).currentmonitor is Monitor information.](../../../assets/image/property-type-change.svg)

#### Finding property names by type

Once you know what information you want, you can construct a property name in the following order.

![From the Balloon information page, select the target currentghost.balloon and the property name craftmanw, and join them as currentghost.balloon.craftmanw.](../../../assets/image/property-type-find.svg)

There are seven types, listed below. Some properties, such as `system.year` and `baseware.version`, can be written directly without considering a type.

| Type | Example syntax for specifying a target | Example with a property name |
|---|---|---|
| [Ghost information](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell information](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon information](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline information](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin information](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [Monitor information](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [Usage rate information](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
