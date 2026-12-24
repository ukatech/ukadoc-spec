# descript.txt（balloon的）

## 概要

balloon的基本設定檔。<br />
除了balloon名稱和作者資訊外，也設定元件的顯示位置及文字顯示等事項。

descript.txt是整個balloon的標準設定，在此設定之上，再透過各balloon surface的個別設定檔[balloon(s/k)\*s.txt](../balloonsoption/index.md)進行調整。

## 記述例 與基本寫法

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

與ghost或shell的descript.txt相比，其特點是在規格上或實際上必須設定的項目非常多。在SSP中，省略的項目會使用下列預設值，但不一定適合balloon圖片，因此建議不要省略位置項目。

在SSP中，為balloon設定homeurl後，也可以從檔案總管等處進行network update。

另外，以\\或%開頭的字串會被視為Sakura Script或環境變數的標籤，並因安全性風險而被捨棄。若要將它們當作一般文字使用，必須以\\\\或\\%等方式跳脫。

## 位置的預設值

若省略位置項目，SSP會使用下列位置。

![balloon圖片上的預設位置。origin從左上起為14,14，arrow0從右上起為-20,15，arrow1從右下起為-20,-15，number從右下起為-30,-30，onlinemarker與sstpmarker從左下起為20,-15，sstpmessage從左下起為40,-15](../../../assets/image/balloon-default-position.svg)

直排（[vertical](vertical.md)為1）時，會配合文字行進方向變更如下。

| 項目 | 橫排 | 直排 |
|---|---|---|
| [validrect](validrect.left.md)（left, top, right, bottom） | 0, 0, 0, -15 | 15, 0, 0, 0（4項皆省略時） |
| [origin](origin.x.md)（x, y） | 14, 14 | -14, 14 |
| [arrow0](arrow0.x.md)（x, y） | -20, 15 | -15, -20 |
| [arrow1](arrow1.x.md)（x, y） | -20, -15 | 15, -20 |
| [onlinemarker](onlinemarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmarker](sstpmarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmessage](sstpmessage.x.md)（x, y） | 40, -15 | 15, 40 |
| [number](number.x.md)（x, y） | -30, -30 | 30, -30 |

[clickwaitmarker](clickwaitmarker.x.md)與arrow1的位置相同。

## 顏色的預設值

某些顏色項目省略時會使用其他項目的顏色。例如省略[cursor.font.color](cursor.font.color.r.md)時，會使用[font.color](font.color.r.md)的顏色。<br />
這類項目應一併寫出r、g、b三個分量。只要寫了其中一個，未寫的分量就會變成0，而不是使用其他項目的值。
