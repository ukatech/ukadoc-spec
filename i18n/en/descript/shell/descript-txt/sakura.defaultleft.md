# sakura.defaultleft,X coordinate

**カテゴリ:** descript.txt

The X coordinate of the default position of the main character (`\0`). Places the left edge of the character window at this position.<br />
The value format and meaning (units, coordinate system, negative values, handling of --, and conditions under which it is ignored) are the same as for the SHIORI resource [sakura.defaultleft](../../../list/shiori-resource/ghost/sakura.defaultleft.md). A negative value specifies a margin from the right edge.\[2.9.13\]<br />
The order of precedence is SHIORI resource > shell's descript.txt (this setting) > ghost's descript.txt. If [sakura.defaultx](sakura.defaultx.md) is also specified in the same descript.txt, it takes precedence.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** No value (the main character is placed at the bottom right of the primary monitor's work area)

**対応:** SSP
