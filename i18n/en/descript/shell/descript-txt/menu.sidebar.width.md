# menu.sidebar.width,number

**カテゴリ:** descript.txt

Width of the sidebar in the owner draw menu, in pixels. A value of 0 is treated as unspecified.<br />
If the value is larger than the sidebar image ([menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md)), the remaining area is filled with the color at the edge of the image. If neither an image nor [menu.sidebar.text](menu.sidebar.text.md) is present and only this value is specified, a sidebar of that width is displayed as a solid color.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's value takes precedence.

**既定値:** Width of the sidebar image (if there is no image and only [menu.sidebar.text](menu.sidebar.text.md) is present, a width matching the text height)

**対応:** SSP
