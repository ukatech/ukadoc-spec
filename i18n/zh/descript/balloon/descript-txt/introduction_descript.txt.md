# descript.txt（Balloon 的）

## 概述

balloon 的基本设置文件。<br />
除 balloon 名称和作者信息外，还设置部件的显示位置和文字显示等内容。

descript.txt 是整个 balloon 的默认设置；在此基础上，通过各 balloon surface 的单独设置文件 [balloon(s/k)\*s.txt](../balloonsoption/index.md)进行调整。覆盖关系和例外情况参见[通过单独指定覆盖](../balloonsoption/caption_override.md)。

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

与 ghost 和 shell 的 descript.txt 相比，其特点是有非常多的项目在规范上或实际上必须设置。在 SSP 中，省略的项目会使用下列默认值，但这些值不一定适合 balloon 的图像，因此建议不要省略位置项目。

在 SSP 中，为 balloon 设置 homeurl 后，也可以从资源管理器等处进行 network update。

此外，以 \\ 或 % 开头的字符串会被视为 Sakura Script 或环境变量标签，并因安全风险而被丢弃。如果只想将它们作为普通字符使用，需要用 \\\\ 或 \\% 等形式转义。

## 位置默认值

省略位置项目时，SSP 使用以下位置。

![balloon 图像上的默认位置。origin 为距左上角 14,14，arrow0 为距右上角 -20,15，arrow1 为距右下角 -20,-15，number 为距右下角 -30,-30，onlinemarker 和 sstpmarker 为距左下角 20,-15，sstpmessage 为距左下角 40,-15](../../../assets/image/balloon-default-position.svg)

竖排（[vertical](vertical.md) 为 1）时，会根据文字的行进方向变为以下位置。

| 项目 | 横排 | 竖排 |
|---|---|---|
| [validrect](validrect.left.md)（left, top, right, bottom） | 0, 0, 0, -15 | 15, 0, 0, 0（4 个均省略时） |
| [origin](origin.x.md)（x, y） | 14, 14 | -14, 14 |
| [arrow0](arrow0.x.md)（x, y） | -20, 15 | -15, -20 |
| [arrow1](arrow1.x.md)（x, y） | -20, -15 | 15, -20 |
| [onlinemarker](onlinemarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmarker](sstpmarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmessage](sstpmessage.x.md)（x, y） | 40, -15 | 15, 40 |
| [number](number.x.md)（x, y） | -30, -30 | 30, -30 |

[clickwaitmarker](clickwaitmarker.x.md) 与 arrow1 的位置相同。

## 颜色默认值

有些颜色项目在省略时会使用其他项目的颜色。例如，省略 [cursor.font.color](cursor.font.color.r.md) 时会使用 [font.color](font.color.r.md) 的颜色。<br />
此类项目必须同时写入 r、g、b 三个分量。只要写入其中一个，未写入的分量就会变为 0，而不是使用其他项目的值。
