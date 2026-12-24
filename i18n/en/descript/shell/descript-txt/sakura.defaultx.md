# sakura.defaultx,X coordinate

**カテゴリ:** descript.txt

The X coordinate of the default position of the main character (`\0`). Places the surface's reference point (normally the bottom center of the surface) at this position.\[2.9.13\]<br />
The value format and meaning (units, coordinate system, negative values, handling of --, and conditions under which it is ignored) are the same as for the SHIORI resource [sakura.defaultx](../../../list/shiori-resource/ghost/sakura.defaultx.md).<br />
The order of precedence is SHIORI resource > shell's descript.txt (this setting) > ghost's descript.txt.<br />
If [sakura.defaultleft](sakura.defaultleft.md) is also specified in the same descript.txt, this setting (defaultx) takes precedence.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** No value (the main character is placed at the bottom right of the primary monitor's work area)

**対応:** SSP
