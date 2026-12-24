# descript.txt（Balloon的）

## 概要

balloon的基本设置文件。<br />
除balloon名称和作者信息外，还设置部件的显示位置和文字显示等内容。

descript.txt是整个balloon的标准设置，在此基础上，再通过各balloon surface的独立设置文件[balloon(s/k)\*s.txt](../balloonsoption/index.md)进行调整。

## 記述例 与基本写法

```
charset,Shift_JIS
type,balloon
name,凡例さんの吹き出し
homeurl,http://ssp.shillest.net/ukadoc/manual/hogehoge/example/

craftman,ukadog
craftmanw,うか犬
craftmanurl,http://ssp.shillest.net/ukadoc/manual/index.html

origin.x,14
origin.y,14

validrect.left,0
validrect.top,0
validrect.right,0
validrect.bottom,-12

wordwrappoint.x,-20

font.color.r,0
font.color.g,0
font.color.b,0

cursor.blendmethod,mergepennot
cursor.style,square
cursor.brush.color.r,0
cursor.brush.color.g,127
cursor.brush.color.b,127
cursor.pen.color.r,0
cursor.pen.color.g,0
cursor.pen.color.b,0
cursor.font.color.r,0
cursor.font.color.g,0
cursor.font.color.b,0

arrow0.x,296
arrow0.y,8
arrow1.x,296
arrow1.y,-18

onlinemarker.x,16
onlinemarker.y,-27

sstpmarker.x,16
sstpmarker.y,-20
sstpmessage.x,28
sstpmessage.y,-21
sstpmessage.font.name,ＭＳ ゴシック
sstpmessage.font.height,7
number.font.name,Arial
number.font.height,10
number.font.color.r,0
number.font.color.g,0
number.font.color.b,0
number.xr,-28
number.y,-24

communicatebox.x,8
communicatebox.y,21
communicatebox.width,385
communicatebox.height,20
```

与ghost和shell的descript.txt相比，其特点是在规范上或实际上必须设置的项目非常多。在SSP中，省略的项目会使用下方的默认值，但这些值不一定适合balloon图像，因此最好不要省略位置项目。

在SSP中，为balloon设置homeurl后，也可以从资源管理器等处进行network update。

另外，以\\或%开头的字符串会被视为Sakura Script或环境变量的标签，并因安全风险而被丢弃。如果只是想将它们作为普通字符使用，需要写成\\\\或\\%等形式进行转义。

## 位置的默认值

省略位置项目时，SSP会使用以下位置。

![balloon图像上的默认位置。origin为距左上角14,14，arrow0为距右上角-20,15，arrow1为距右下角-20,-15，number为距右下角-30,-30，onlinemarker和sstpmarker为距左下角20,-15，sstpmessage为距左下角40,-15](../../../assets/image/balloon-default-position.svg)

竖排（[vertical](vertical.md)为1）时，位置会根据文字前进方向作如下变化。

| 项目 | 横排 | 竖排 |
|---|---|---|
| [validrect](validrect.left.md)（left, top, right, bottom） | 0, 0, 0, -15 | 15, 0, 0, 0（全部4项均省略时） |
| [origin](origin.x.md)（x, y） | 14, 14 | -14, 14 |
| [arrow0](arrow0.x.md)（x, y） | -20, 15 | -15, -20 |
| [arrow1](arrow1.x.md)（x, y） | -20, -15 | 15, -20 |
| [onlinemarker](onlinemarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmarker](sstpmarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmessage](sstpmessage.x.md)（x, y） | 40, -15 | 15, 40 |
| [number](number.x.md)（x, y） | -30, -30 | 30, -30 |

[clickwaitmarker](clickwaitmarker.x.md)与arrow1的位置相同。

## 颜色的默认值

有些颜色项目省略时会使用其他项目的颜色。例如，省略[cursor.font.color](cursor.font.color.r.md)时会使用[font.color](font.color.r.md)的颜色。<br />
此类项目应同时指定r、g、b这3个分量。只要指定了其中一个，未指定的分量就会变为0，而不是使用其他项目的值。
