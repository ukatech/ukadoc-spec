# vertical,0/1

**カテゴリ:** descript.txt

指定为1时，此balloon的文本将以日语竖排方式显示（字符从上到下排列，列从右向左排列）。

使用竖排时，descript.txt中坐标指定的含义会如下改变。坐标本身仍以balloon图像的左上角为原点。

- origin.x … *第1列的右端*。列从此处向左排列。通常不指定，而是交由validrect定义。
- origin.y … 字符排列的起始位置（第1个字符的上端）。通常不指定，而是交由validrect定义。
- validrect … 不变。允许绘制文本的范围。
- 换行位置通过[wordwrappoint.y](wordwrappoint.y.md)指定。wordwrappoint.x将被忽略。
- SSTP消息的显示结束位置通过[sstpmessage.yb](sstpmessage.yb.md)指定。sstpmessage.xr将被忽略。
- [number.y](number.y.md)（＝number.yb） … 计数器数值的*下端*。数值从此处向上延伸。[number.x](number.x.md)（＝number.xr）表示放置数值的列的位置。

对于origin.x和number.x等需要以右端为基准的坐标，可以按照[\*1](../index.md#balloon設定)的规则写成负值（例如：origin.x,-14 表示距离balloon图像右端14像素）。

系统会自动使用指定字体名对应的竖排字体变体（字体名前带有@的字体）。<br />
如果指定的字体没有竖排变体（如放在balloon文件夹中的字体文件或西文字体），系统会自动替换为环境中标准黑体的竖排变体。

另请注意，以下项目将按照“以字符排列方向为基准的方向”而非“屏幕上的方向”工作。

- `\f[align,～]`表示列内字符对齐方式（left＝上对齐，right＝下对齐），`\f[valign,～]`表示沿列宽方向的对齐方式（top＝右对齐，bottom＝左对齐）。
- arrow0（向上滚动）和arrow1（向下滚动）在含义上分别变为向右和向左滚动。图像和位置需要由balloon提供。
- 下划线（font.underline、`\f[underline,true]`及锚点的下划线）绘制在列的右侧。

作为限制，SSTP标记的发送方显示和network update的进度显示也会以竖排方式绘制。输入框（communicatebox）仍为横排。

也可以在balloon各surface对应的[balloon(s/k)\*s.txt](../balloonsoption/index.md)中指定，但如果在同一balloon中按surface切换竖排和横排，切换前显示的文本布局会发生错乱。

如果仅通过[单独指定](../balloonsoption/caption_override.md)启用竖排，位置的默认值不会切换为竖排用值。位置项目也需要写入单独指定中。

**既定値:** 0（横排）

**対応:** SSP 2.8.80
