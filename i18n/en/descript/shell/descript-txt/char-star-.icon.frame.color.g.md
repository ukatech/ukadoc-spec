# char\*.icon.frame.color.g,number

**カテゴリ:** descript.txt

The green component (0–255) of the frame around the icon (face thumbnail) for the second and subsequent characters when displayed in the [backlog (speech history) window](../../../list/sakura-script/open/bang-open-backlogviewer.md). [Note](note-1.md#アイコン枠色の明度調整について)

[This can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's value takes precedence.

**既定値:** 255 (if none of r, g, or b is specified, the frame is green. If any component is specified, unspecified components are 0)

**対応:** SSP 2.8.53
