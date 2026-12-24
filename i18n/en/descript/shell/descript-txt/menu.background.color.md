# menu.background.color,Color

**カテゴリ:** descript.txt

The background color of normal items in the owner draw menu. If the image ([menu.background.bitmap.filename](menu.background.bitmap.filename.md)) is absent, the entire item is filled with this color.<br />
If an image is present, SSP does not use this setting; areas not covered by the image are filled with the color at its edge (the bottom-left corner, or the top-left corner if the image is aligned to the bottom edge).<br />
Specify the color as a color name (such as `red`), `#RRGGBB`, or `#RGB` (the `#` may be omitted).<br />
Red, green, and blue can also be specified separately by writing values from 0 to 255 in `menu.background.color.r` / `menu.background.color.g` / `menu.background.color.b`.

[This can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's value takes precedence.

**既定値:** The OS menu color

**対応:** SSP
