# balloons\*s.txt/balloonk\*s.txt

## 概要

针对 balloon 的各个 surface（balloons0.png、balloonk0.png、...）和输入框的单独设置文件。<br />
以 descript.txt 中的设置为默认设置，在此设置相同项目时，仅覆盖已设置的项目。有关覆盖方式和例外情况，参见[通过单独指定进行覆盖](caption_override.md)。

每个 surface 可准备一个文件（例如 balloons0.png 对应 balloons0s.txt，注意文件名末尾的 s）。

基本上可以设置所有项目，但 name、dpi 等与整个 balloon 有关的设置[不能在单独指定中使用](caption_override.md#個別指定では使われない項目)。<br />
另外，增加了用于调整相对于 shell 侧 surface 的显示位置的设置 windowposition.x、windowposition.y（仅 SSP 也可在 descript.txt 中设置）。

对于多行输入框使用的 balloonc5.png(SSP 2.9.10)，balloonc5s.txt 中的 communicatebox.x/y/width/height 表示输入区域及其下方按钮行的总范围。<br />
此范围不继承 descript.txt 中的值（用于单行输入框）。如果未在 balloonc5s.txt 中指定，则使用距图像四边向内 8 像素的范围。<br />
文字大小遵循 balloonc5s.txt 中的 font.height（省略时使用 descript.txt 的 font.height），字体和颜色遵循 communicatebox.font.name/font.color/background.color。

**対応:** Materia / SSP / CROW
