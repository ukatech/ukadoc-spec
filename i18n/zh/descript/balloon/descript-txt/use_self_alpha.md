# use_self_alpha,值

**カテゴリ:** descript.txt

指定 1 或 true 时，带透明度的图像（带 alpha 通道的 PNG）以及有 .pna 的 surface 会参考 alpha 通道并将其用作透明度。如果既没有 alpha 通道也没有 .pna，则采用以图像左上角颜色为键色的传统行为。<br />
指定 full 时，除上述行为外，还会将没有 alpha 通道的 surface 全部视为不透明（不对左上角的键色进行透明处理）。<br />
注意，输入框类 balloon 还需要将 use_input_alpha 设为 1，才能实现半透明。<br />
此设置只能应用于整个 balloon，无法通过[单独指定](../balloonsoption/caption_override.md)覆盖。

**既定値:** 0

**対応:** SSP
