# sakura.defaultx,X坐标

**カテゴリ:** descript.txt

本体侧（`\0`）默认位置的X坐标。将 surface 的基准点（通常为 surface 的底部中央）放在此位置。\[2.9.13\]<br />
值的格式和含义（单位、坐标系、负值、--的处理方式及失效条件）与 SHIORI 资源的[sakura.defaultx](../../../list/shiori-resource/ghost/sakura.defaultx.md)相同。<br />
优先级为 SHIORI 资源＞shell 侧的 descript.txt（此项）＞ghost 侧的 descript.txt。<br />
如果同一个 descript.txt 中也写入了[sakura.defaultleft](sakura.defaultleft.md)，则此项（defaultx）优先。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两边都写入时，shell 侧优先。

**既定値:** 无值（本体侧放置在主显示器工作区的右下角）

**対応:** SSP
