# seriko.use_self_alpha,值

**カテゴリ:** descript.txt

指定 1 或 true 时，对带透明度的图像（带 alpha 通道的 PNG）以及有 .pna 的图像，参照 alpha 通道来确定透明度。如果 alpha 通道和 .pna 均不存在，则采用以图像左上角颜色为键色的原有行为。<br />
指定 full 时，除上述行为外，还将没有 alpha 通道的图像全部视为不透明（不将左上角键色设为透明）。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两侧均有指定时，shell 侧优先。

**既定値:** 0

**対応:** SSP
