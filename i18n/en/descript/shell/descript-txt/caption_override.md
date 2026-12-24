# shell override

## How it works

Some items can be specified in both the ghost's `descript.txt` (`ghost/master/descript.txt`) and the shell's `descript.txt` (`shell/シェル名/descript.txt`). Items specified in the ghost apply to all shells, while items specified in a shell override the ghost's settings only while that shell is in use. This is called shell override.

When loading a shell, SSP layers settings in the order of default values, the ghost's `descript.txt`, and the shell's `descript.txt`. Settings are layered by item, not by file. Items not specified in the shell retain their ghost-side values.

![Default values, ghost, and shell are layered in that order, and the topmost value specified for each item is used. sakura.balloon.offsetx, specified in both, uses the shell value; sakura.balloon.offsety, specified only in the ghost, uses the ghost value; and kero.seriko.defaultsurface, specified in neither, uses the default value](../../../assets/image/shell-override-layer.svg)

The settings in the diagram above are written as follows.

ghost/master/descript.txt (relevant lines only)

```
sakura.balloon.offsetx,20
sakura.balloon.offsety,80
```

shell/summer/descript.txt (relevant lines only)

```
seriko.dpi,120
sakura.balloon.offsetx,-10
```

Since `offsetx` and `offsety` are separate items, specifying only `offsetx` in the shell leaves `offsety` at the ghost's value of 80.

## Where to specify items

| Item | Where to specify | If specified in both |
|---|---|---|
| Items listed only in the [ghost's descript.txt](../../ghost/descript-txt/index.md), such as `shiori` `makoto` `sstp.*` `icon` `install.accept` `name.allowoverride` `seriko.defaultsurfacedirectoryname` | Ghost | - |
| `menu,hidden` and dressup (`bindgroup` `bindoption` `menuitem` `menuitemex` `sakura.menu`, etc.) | Shell | Dressup definitions do not override each other, and some cause duplicate definition errors. Specify them only in the shell |
| `charset` `type` `name` `id` `craftman` `craftmanw` `craftmanurl` `homeurl` `readme` `metainfo`, etc. | Each | Neither overrides the other. The ghost's entries describe the ghost itself, and the shell's entries describe the shell itself |
| [balloon](balloon.md) [default.balloon.path](default.balloon.path.md) | Either | The shell takes precedence, but recommended balloons and user selections also have an order of precedence. See [balloon](balloon.md) |
| Items marked "Can also be specified in the ghost's descript.txt" | Either | The shell takes precedence (as explained on this page) |

Specify values that should be the same for all shells in the ghost, and values that depend on the shell's artwork or size in the shell.

## Global and per-character settings

For items with both global settings (such as `seriko.alignmenttodesktop`) and per-character settings (such as `sakura.seriko.alignmenttodesktop`), precedence depends on whether they are specified in the ghost or the shell. The order varies by item.

![For seriko.alignmenttodesktop and seriko.overlap.ratio, precedence is shell per-character, shell global, ghost per-character, then ghost global. For balloon.defaultsurface, precedence is shell per-character, ghost per-character, shell global, then ghost global](../../../assets/image/shell-override-order.svg)

- For [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) and [seriko.overlap.ratio](seriko.overlap.ratio.md), specifying a global setting in the shell clears all previously read per-character settings. This clears not only ghost settings but also settings on earlier lines in the same shell's `descript.txt`, so specify the global setting first and per-character settings afterward in the shell.
- For [balloon.defaultsurface](balloon.defaultsurface.md), per-character settings take precedence over global settings even when specified in the ghost. To change them from the shell, specify the per-character items.
- For [balloon.dontmove](balloon.dontmove.md) and [balloon.syncscale](balloon.syncscale.md), the setting is enabled if either the global or per-character value is true. If the ghost has a global value of true, specifying false per character in the shell does not disable it. Specify a global value in the shell, such as `balloon.dontmove,false`.

## Common pitfalls

### Balloon position (directional items)

Items such as [sakura.balloon.offsetx](sakura.balloon.offsetx.md) with a single character indicating direction (l / r / c / b) are overridden separately from items without that character. After that, the directional value is used if present.

| Ghost | Shell | Value when displayed on the left |
|---|---|---|
| `sakura.balloon.offsetx,20` | `sakura.balloon.offsetx,-10` | -10 |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetx,-10` | 20 (the ghost's `offsetxl` remains) |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetxl,-10` | -10 |

If a directional item is specified in the ghost, specify the item for the same direction in the shell.

### Names

The shell's `sakura.name` `kero.name` `char*.name` `sakura.name2` `sakura.friend.name` are not used if the ghost's [name.allowoverride](../../ghost/descript-txt/name.allowoverride.md) is 0.

### Default position

Two items that specify the same axis, such as `sakura.defaultx` and `sakura.defaultleft`, are overridden together. If either is specified in the shell, neither ghost setting is used. Furthermore, a value returned by the [SHIORI Resource with the same name](../../../list/shiori-resource/ghost/sakura.defaultx.md) takes precedence over both `descript.txt` files.

### Removing an override and restoring the default

There is no way for a shell to return a ghost setting to an "unspecified" state. To restore the default, specify the default value in the shell (such as `sakura.balloon.offsetx,0`).<br />
Items such as default positions (`sakura.defaultx`, etc.), for which being "unspecified" has meaning and no value produces the same behavior, cannot be cleared by the shell. If they need to vary by shell, leave them unspecified in the ghost.

## Items specifying file names

For items that specify image or cursor file names, even when specified in the ghost, files are searched for first in the shell folder and then in `ghost/master`. For example, you can specify `mousecursor.hand,hand.cur` in the ghost and place a different `hand.cur` only in the folders of shells that use a special cursor.

## Relationship with surfaces.txt

`balloon.offsetx` and `balloon.offsety` can also be specified per surface in [surfaces.txt](../../shell-surfaces/surface-brace/sakura.balloon.offsetx.md). While that surface is displayed, the `surfaces.txt` settings take precedence over both `descript.txt` files.
