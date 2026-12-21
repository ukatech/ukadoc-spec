# Ghost information

**カテゴリ:** Property system \> Type

Information about one ghost. The same property names can be appended to any of the expressions in "Specifying the target".

## Specifying the target

| Syntax | Example | Target |
|---|---|---|
| [currentghost](../currentghost.md) | `currentghost.name` | The current ghost |
| [ghostlist(ghost name/main character name/path)](../ghostlist.md) | `ghostlist(Emily/Phase4.5).name` | An installed ghost matching the name or other value |
| [ghostlist.index(ID)](../ghostlist.index-ID.md) | `ghostlist.index(0).name` | The installed ghost at index ID |
| [ghostlist.current](../ghostlist.current.md) | `ghostlist.current.name` | The current ghost |
| [activeghostlist(ghost name/main character name/path)](../activeghostlist.md) | `activeghostlist(Emily/Phase4.5).name` | A running ghost matching the name or other value |
| [activeghostlist.index(ID)](../activeghostlist.index-ID.md) | `activeghostlist.index(0).name` | The running ghost at index ID |
| [activeghostlist.current](../activeghostlist.current.md) | `activeghostlist.current.name` | The current ghost |
| [history.ghost(ghost name/path)](../history.ghost.md) | `history.ghost(Emily/Phase4.5).name` | A recently used ghost matching the name or other value |
| [history.ghost.index(ID)](../history.ghost.index-ID.md) | `history.ghost.index(0).name` | The recently used ghost at index ID |

IDs start at 0. Get the counts with [ghostlist.count](../ghostlist.count.md), [activeghostlist.count](../activeghostlist.count.md), and [history.ghost.count](../history.ghost.count.md).

## Properties available at any time

| Property name | Description |
|---|---|
| [name](../general-property/name.md) | Name |
| [sakuraname](../general-property/sakuraname.md) | Main character's name |
| [keroname](../general-property/keroname.md) | Partner character's name |
| [craftmanw](../general-property/craftmanw.md) | Author's name |
| [craftmanurl](../general-property/craftmanurl.md) | Distribution URL |
| [path](../general-property/path.md) | Path |
| [thumbnail](../general-property/thumbnail.md) | Thumbnail |
| [update_result](../general-property/update_result.md) | Update result |
| [update_time](../general-property/update_time.md) | Update time |
| [install_time](../general-property/install_time.md) | Installation date and time |
| [firstboot_time](../general-property/firstboot_time.md) | Date and time of first launch |
| [lastboot_time](../general-property/lastboot_time.md) | Date and time of last launch |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | metainfo in descript.txt |
| [githubrepo](../general-property/githubrepo.md) | githubrepo in descript.txt |
| [uuid_base](../general-property/uuid_base.md) | uuid_base in descript.txt |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | Position in the list |
| [icon](../ghostlist-.icon.md) | Icon path |
| [recommended.balloon.name](../general-property/recommended.balloon.name.md) | recommended.balloon in descript.txt |
| [recommended.balloon.path](../general-property/recommended.balloon.path.md) | recommended.balloon.path in descript.txt |
| [recommended.balloon.forceupdate](../general-property/recommended.balloon.forceupdate.md) | recommended.balloon.forceupdate in descript.txt |
| [shiori.variable name](../general-property/shiori.md) | SHIORI variable (CROW only) |

## Properties available only for running ghosts

The examples in the table use `currentghost`. Other expressions, such as `activeghostlist(Emily/Phase4.5).scope(0).surface.num`, also work if the specified ghost is running. Retrieval fails if it is not running.

| Property name | Example | Description |
|---|---|---|
| [status](../currentghost.status.md) | `currentghost.status` | Execution status |
| [username](../general-property/username.md) | `currentghost.username` | Name used to address the user |
| [scope.count](../currentghost.scope.count.md) | `currentghost.scope.count` | Maximum number of active characters |
| [scope(ID).surface.num](../currentghost.scope-ID-.surface.num.md) | `currentghost.scope(0).surface.num` | Surface ID |
| [scope(ID).x](../currentghost.scope-ID-.x.md), [scope(ID).y](../currentghost.scope-ID-.y.md) | `currentghost.scope(0).x` | Coordinates of the surface reference point |
| [scope(ID).rect](../currentghost.scope-ID-.rect.md) | `currentghost.scope(0).rect` | Surface rectangle coordinates |
| [scope(ID).name](../currentghost.scope-ID-.name.md) | `currentghost.scope(0).name` | Character name |
| scope(ID).currentmonitor | `currentghost.scope(0).currentmonitor.work` | [Monitor information](monitor-info.md) for the monitor displaying the character |
| shelllist | `currentghost.shelllist.current.name` | [Shell information](shell-info.md) |
| balloon | `currentghost.balloon.name` | [Balloon information](balloon-info.md) for the balloon in use |
| [balloon.scope(ID).validwidth](../currentghost.balloon.scope-ID-.validwidth.md), etc. | `currentghost.balloon.scope(0).validwidth` | State of the displayed balloon |
| [mousecursor](../currentghost.mousecursor.md) | `currentghost.mousecursor` | Mouse cursor |
| [sakura.bind.menu](../general-property/sakura.bind.menu.md), etc. | `currentghost.sakura.bind.menu` | Hidden state of the dressup menu |
| [seriko.surfacelist.all](../currentghost.seriko.surfacelist.all.md), etc. | `currentghost.seriko.surfacelist.all` | Surface list, cursor and tooltip definitions, etc. |
| [sound](../currentghost.sound.md) | `currentghost.sound.index(0).name` | Information about managed media |
| [ext.extension property name](../activeghostlist-.ext.md) | `activeghostlist(Emily/Phase4.5).ext.拡張プロパティ名` | Extension property specific to the ghost |

Properties marked *\[SET enabled\]* can also be written using expressions other than `currentghost` if the specified ghost is running (except `history.ghost`).<br />
In SSP 2.9.52 and earlier, even if another ghost is specified, as in `ghostlist(Emily/Phase4.5)`, the value is written to the ghost that executed the script.
