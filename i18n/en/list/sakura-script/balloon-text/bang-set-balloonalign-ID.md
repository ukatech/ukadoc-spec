# `\![set,balloonalign,ID]`

**カテゴリ:** Balloon, text command

Changes the balloon's display direction according to the ID below. The following IDs can be specified.<br />
The [balloon.offsetx and balloon.offsety values in the shell's descript.txt](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md) and the [balloon.offsetx and balloon.offsety values in surfaces.txt](../../../descript/shell-surfaces/surface-brace/sakura.balloon.offsetx.md) are applied relative to the positions below.<br />
If ID is omitted, the setting made by this tag is canceled and settings such as [balloon.alignment in the shell's descript.txt](../../../descript/shell/descript-txt/sakura.balloon.alignment.md) are restored.

Valid until the ghost exits.

- **left**: The balloon's top-right corner touches the shell's top-left corner.
- **center**: The balloon's bottom center touches the shell's top center.
- **top**: Same as center.
- **right**: The balloon's top-left corner touches the shell's top-right corner.
- **bottom**: The balloon's top center touches the shell's bottom center.
- **none**: Switches between left and right based on the coordinates. Switches if the balloon would be clipped after dragging the shell.
- **Other**: Same as none.

Different offset values can be used for each direction. offsetxl/offsetxr take precedence for left/right, offsetxc for center and top, and offsetxb for bottom (or offsetxc if absent). See [sakura.balloon.offsetx](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md) for details.

**対応:** SSP

## 記述例

```sakurascript
\0\![set,balloonalign,top]本体側バルーンを、シェルの頭上に表示。\1\![set,balloonalign,right]相方側バルーンを、シェルの右側に表示。
```
