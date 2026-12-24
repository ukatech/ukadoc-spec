# sakura.balloon.offsetx,Coordinate

**カテゴリ:** descript.txt

The X coordinate of the main character's balloon position.<br />
Appending a single direction letter to offsetx / offsety allows different values to be used depending on where the balloon is displayed (SSP only).

- **offsetx / offsety**: No direction specified. The default used when the settings below are not specified.
- **offsetxl / offsetyl**: When the balloon is displayed to the left of the shell.
- **offsetxr / offsetyr**: When the balloon is displayed to the right of the shell.
- **offsetxc / offsetyc**: When the balloon is displayed above or below the shell. Used for both centered positions.
- **offsetxb / offsetyb**: When the balloon is displayed below the shell. Use this to specify different values for above and below.

The following describes which values are used when settings are not specified. The X and Y coordinates are determined independently.

- **When offsetxb is absent**: Look for offsetxc, then offsetx.
- **When offsetxc / offsetxl / offsetxr are absent**: Use offsetx.

The position is determined by [windowposition.x](../../balloon/descript-txt/windowposition.x.md) in the balloon's descript.txt, [sakura.balloon.alignment](sakura.balloon.alignment.md) in the shell, and the Sakura Script command [`\![set,balloonalign,ID]`](../../../list/sakura-script/balloon-text/bang-set-balloonalign-ID.md).

**Pay attention to the signs.** A positive X coordinate moves the balloon toward the shell: rightward when displayed on the left and **leftward** when displayed on the right (rightward when displayed above or below). A positive Y coordinate always moves downward.<br />
However, the zero position (reference point) differs by direction. For left and right, it is where the top edges of the balloon and shell image align; above, where the balloon's bottom edge touches the top edge of the shell image; below, where the balloon's top edge touches the bottom edge of the shell image.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** 0

**対応:** Materia / SSP / CROW
