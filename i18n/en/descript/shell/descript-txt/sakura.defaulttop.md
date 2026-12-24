# sakura.defaulttop,Y coordinate

**カテゴリ:** descript.txt

The Y coordinate of the default position of the main character (`\0`). Places the top edge of the character window at this position.<br />
The value format and meaning (units, coordinate system, negative values, handling of --, and conditions under which it is ignored) are the same as for the SHIORI resource [sakura.defaulttop](../../../list/shiori-resource/ghost/sakura.defaulttop.md). A negative value specifies a margin from the bottom edge.\[2.9.13\]<br />
Effective only when settings do not align the character to the top or bottom edge, such as when [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) is free.<br />
The order of precedence is SHIORI resource > shell's descript.txt (this setting) > ghost's descript.txt. If [sakura.defaulty](sakura.defaulty.md) is also specified in the same descript.txt, it takes precedence.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** No value (the main character is placed at the bottom edge of the work area)

**対応:** SSP
