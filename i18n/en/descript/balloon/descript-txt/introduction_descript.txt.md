# descript.txt (balloon)

## Overview

The balloon's basic configuration file.<br />
It specifies the balloon name and author information, as well as settings such as part positions and text display.

descript.txt provides default settings for the entire balloon. Each balloon surface can then be adjusted in its own configuration file, [balloon(s/k)\*s.txt](../balloonsoption/index.md).

## 記述例 and basic usage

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

Compared with ghost and shell descript.txt files, this file has many items that are required by the specification or in practice. SSP uses the defaults below for omitted items, but they may not suit the balloon image, so it is advisable to specify all position items.

In SSP, setting homeurl for a balloon enables network updates from Explorer and similar applications.

Strings beginning with \\ or % are treated as Sakura Script or environment variable tags and discarded because of security risks. To include them as literal characters, escape them as \\\\ or \\%, respectively.

## Default positions

If position items are omitted, SSP uses the following positions.

![Default positions on the balloon image. origin is 14,14 from the top left; arrow0 is -20,15 from the top right; arrow1 is -20,-15 from the bottom right; number is -30,-30 from the bottom right; onlinemarker and sstpmarker are 20,-15 from the bottom left; sstpmessage is 40,-15 from the bottom left](../../../assets/image/balloon-default-position.svg)

For vertical writing ([vertical](vertical.md) is 1), the positions change as follows to match the direction of text flow.

| Item | Horizontal writing | Vertical writing |
|---|---|---|
| [validrect](validrect.left.md) (left, top, right, bottom) | 0, 0, 0, -15 | 15, 0, 0, 0 (when all four are omitted) |
| [origin](origin.x.md) (x, y) | 14, 14 | -14, 14 |
| [arrow0](arrow0.x.md) (x, y) | -20, 15 | -15, -20 |
| [arrow1](arrow1.x.md) (x, y) | -20, -15 | 15, -20 |
| [onlinemarker](onlinemarker.x.md) (x, y) | 20, -15 | 15, 20 |
| [sstpmarker](sstpmarker.x.md) (x, y) | 20, -15 | 15, 20 |
| [sstpmessage](sstpmessage.x.md) (x, y) | 40, -15 | 15, 40 |
| [number](number.x.md) (x, y) | -30, -30 | 30, -30 |

[clickwaitmarker](clickwaitmarker.x.md) is positioned at the same location as arrow1.

## Default colors

Some color items use another item's color when omitted. For example, if [cursor.font.color](cursor.font.color.r.md) is omitted, it uses the color of [font.color](font.color.r.md).<br />
For these items, specify all three components, r, g, and b. If even one is specified, omitted components become 0 rather than taking their values from another item.
