# sakura.defaulty,Y coordinate

**カテゴリ:** descript.txt

The Y coordinate of the default position of the main character (`\0`). Places the surface's reference point (normally the bottom center of the surface) at this position.\[2.9.13\]<br />
The value format and meaning (units, coordinate system, negative values, handling of --, and conditions under which it is ignored) are the same as for the SHIORI resource [sakura.defaulty](../../../list/shiori-resource/ghost/sakura.defaulty.md).<br />
The order of precedence is SHIORI resource > shell's descript.txt (this setting) > ghost's descript.txt.<br />
If [sakura.defaulttop](sakura.defaulttop.md) is also specified in the same descript.txt, this setting (defaulty) takes precedence.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** No value (the main character is placed at the bottom edge of the work area)

**対応:** SSP
