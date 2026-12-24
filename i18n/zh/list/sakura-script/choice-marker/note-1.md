# 补充说明

## 形状指定方法

- **square**: 显示矩形。
- **underline**: 显示下划线。
- **square+underline**: 显示矩形和下划线。
- **none**: 不显示。
- **default**: 恢复 balloon 设置中的默认值。

## 文字颜色指定方法

基本上与 HTML、CSS 的颜色表示方法类似。<br />
\[2.8.93\] 不符合以下任何一种格式的值（如非数字的 R,G,B、包含非十六进制字符的颜色代码）会被忽略。此前有时会被视为黑色。

- **R,G,B**: 将红、绿、蓝三原色的亮度分别表示为0～255的十进制数值，并用逗号分隔。<br />
  0,0,0表示黑色，255,255,255表示白色。
- **R%,G%,B%**: 将红、绿、蓝三原色的亮度分别表示为0～100%的百分比，并用逗号分隔。<br />
  0%,0%,0%表示黑色，100%,100%,100%表示白色。
- **十六进制颜色代码**: 如 #07f，在「#」后将红、绿、蓝三原色的亮度分别以*十六进制*表示并连接。<br />
  可以用红、绿、蓝各2位共6位，或各1位共3位表示。<br />
  十六进制中的字母可以使用大写或小写。<br />
  #000000或#000表示黑色，#ffffff或#fff表示白色。
- **预定义关键字**: 可以使用 red、white、black 等表示颜色名称的关键字（全部为小写）指定。<br />
  对于所谓的 X11 color 和 W3C color 定义不同的颜色（如 green、gray），采用 W3C color 的定义。<br />
  颜色示例：[CSS Color Module Level 3 Extended color keywords](http://www.w3.org/TR/css3-color/#svg-color)（外部链接）
- **default**: 在颜色指定部分填写 default，可将指定文字恢复为该文字的默认颜色。<br />
  默认颜色由 balloon 的 descript.txt 等定义（未定义时为黑色）。
- **disable**: 在颜色指定部分填写 disable，可设置为用于禁用状态显示的颜色。
- **default.anchor**: 在颜色指定部分指定 default.anchor，可将指定文字的颜色更改为选中锚点时的默认文字颜色。<br />
  \[2.5.76 - 可用于普通字符串\]
- **default.anchornotselect**: 在颜色指定部分指定 default.anchornotselect，可将指定文字的颜色更改为未选中锚点时的默认文字颜色。<br />
  \[2.5.76 - 可用于普通字符串\]
- **default.anchorvisited**: 在颜色指定部分指定 default.anchorvisited，可将指定文字的颜色更改为已访问锚点的默认文字颜色。<br />
  \[2.5.76 - 可用于普通字符串\]
- **default.cursor**: *※仅可用于指定选项或锚点的文字颜色*。<br />
  在颜色指定部分指定 default.cursor，可将指定文字的颜色更改为选中选项时的默认文字颜色。
- **default.cursornotselect**: *※仅可用于指定选项或锚点的文字颜色*。<br />
  在颜色指定部分指定 default.cursornotselect，可将指定文字的颜色更改为未选中选项时的默认文字颜色。
- **default.plain**: *※仅可用于指定选项或锚点的文字颜色*。<br />
  在颜色指定部分指定 default.plain，可将指定文字的颜色更改为普通文本的默认文字颜色。
