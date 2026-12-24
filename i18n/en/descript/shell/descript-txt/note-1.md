# Notes

## Surface positioning

- **top**: Display attached to the top.
- **bottom**: Display attached to the bottom.
- **free**: Free movement.
- **osuwari,options,…**: \[SSP 2.9.33\] Follow the rectangle of another window or the screen (osuwari). List options separated by commas using the same `--名前=値` format as [`\![set,alignmenttodesktop,osuwari,…]`](../../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md). Example: `sakura.seriko.alignmenttodesktop,osuwari,--target=active,--origin=tr,--x=-20,--y=-90,--xmove,--area=workarea,--side=bottom`

## Balloon positioning

- **none**: Automatic adjustment. If the balloon's [windowposition.x](../../balloon/descript-txt/windowposition.x.md) is center (top) or bottom, follow that setting. If it is numeric, display on the right when the shell's X coordinate is left of the screen center, and on the left when it is right of center.
- **left**: Always display on the left.
- **right**: Always display on the right.
- **top / center**: Always display above the head (centered). \[SSP\]
- **bottom**: Always display at the feet (centered). \[SSP\]

## Menu image positioning

Specify an alignment direction, optionally followed by repeat (tiling) settings.<br />
Example: lefttop<br />
Example: leftbottom+repeat-x+repeat-y

- **lefttop**: \[background/foreground\] Align to the top-left corner.
- **centertop**: \[background/foreground\] Align to the center of the top edge. \[SSP\]
- **righttop**: \[background/foreground\] Align to the top-right corner.
- **leftbottom**: \[background/foreground\] Align to the bottom-left corner. \[SSP\]
- **centerbottom**: \[background/foreground\] Align to the center of the bottom edge. \[SSP\]
- **rightbottom**: \[background/foreground\] Align to the bottom-right corner. \[SSP\]

- **top**: \[sidebar\] Align to the top edge.
- **bottom**: \[sidebar\] Align to the bottom edge.

- **+repeat-x**: \[background/foreground\] Repeat (tile) the image horizontally. \[SSP 2.5.39\]
- **+repeat-y**: \[background/foreground/sidebar\] Repeat (tile) the image vertically. \[SSP 2.5.39\]

## Conditions for fallback to the standard menu

In SSP, the menu settings in `descript.txt` are used if any of the following conditions is met.

- Both the background image (menu.background.bitmap.filename) and the selected-item image (menu.foreground.bitmap.filename) are found
- Neither the background nor the selected-item image is present, and both [menu.background.color](menu.background.color.md) and [menu.foreground.color](menu.foreground.color.md) are specified
- No sidebar image is present, and [menu.sidebar.color](menu.sidebar.color.md) is specified

If none of these conditions is met and no menu is defined in SHIORI Resource, the baseware's standard menu is used instead. In that case, the standard image positions, text colors, and separator colors are used as well as the standard images; the settings in `descript.txt` are ignored.

## Icon frame color brightness adjustment

The color specified by sakura(kero/char\*).icon.frame.color.(r/g/b) is not used directly as the frame color of the backlog (utterance history) window.<br />
Its brightness is adjusted to match the window's UI color scheme, such as dark mode or light mode, before display.<br />
Therefore, values as close as possible to pure primary colors are recommended. (For example, use RGB＝255,0,0 for red.)
