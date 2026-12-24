# sakura.defaultleft,X坐标

**カテゴリ:** descript.txt

本体侧（`\0`）默认位置的X坐标。将角色窗口的左端放在此位置。<br />
值的格式和含义（单位、坐标系、负值、--的处理方式及失效条件）与 SHIORI 资源的[sakura.defaultleft](../../../list/shiori-resource/ghost/sakura.defaultleft.md)相同。负值表示距右端的余量。\[2.9.13\]<br />
优先级为 SHIORI 资源＞shell 侧的 descript.txt（此项）＞ghost 侧的 descript.txt。如果同一个 descript.txt 中也写入了[sakura.defaultx](sakura.defaultx.md)，则后者优先。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两边都写入时，shell 侧优先。

**既定値:** 无值（本体侧放置在主显示器工作区的右下角）

**対応:** SSP
