# menu.sidebar.color,color

**カテゴリ:** descript.txt

Background color of the sidebar in the owner draw menu. If there is no sidebar image ([menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md)) and only [menu.sidebar.text](menu.sidebar.text.md) or [menu.sidebar.width](menu.sidebar.width.md) is specified, the entire sidebar is filled with this color.<br />
If an image is present, SSP does not use this setting. Areas not covered by the image are filled with the color at the edge of the image (the bottom-left corner, or the top-left corner if [menu.sidebar.alignment](menu.sidebar.alignment.md) is set to bottom).<br />
Specify a color name (such as `red`), `#RRGGBB`, or `#RGB` (the `#` may be omitted).<br />
Red, green, and blue can also be specified separately by setting `menu.sidebar.color.r` / `menu.sidebar.color.g` / `menu.sidebar.color.b` to values from 0 to 255.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's value takes precedence.

**既定値:** The same color as [menu.foreground.color](menu.foreground.color.md)

**対応:** SSP
