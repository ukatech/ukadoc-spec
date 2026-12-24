# descript.txt（balloon 的）

## 概要

balloon 的基本設定檔。<br />
除了 balloon 名稱和作者資訊外，也設定元件的顯示位置和文字顯示等事項。

descript.txt 是整個 balloon 的標準設定，其設計是在此設定的基礎上，再以各自的個別設定檔 [balloon(s/k)\*s.txt](../balloonsoption/index.md) 調整 balloon 的各個 surface。設定的套用順序與例外情況請參閱[透過個別指定覆寫](../balloonsoption/caption_override.md)。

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

與 ghost 或 shell 的 descript.txt 相比，其特點是在規格上或實際使用中必須設定的項目非常多。在 SSP 中，省略的項目會使用下列預設值，但不一定適合 balloon 的圖片，因此建議不要省略位置項目。

在 SSP 中，也可以為 balloon 設定 homeurl，以便從檔案總管等處進行 network update。

另外，以 \\ 或 % 開頭的字串會被視為 Sakura Script 或環境變數的標籤，並因安全風險而遭到捨棄。若只想將它們作為一般字元使用，必須以 \\\\ 或 \\% 等形式跳脫。

## 位置的預設值

省略位置項目時，SSP 會使用下列位置。

![balloon 圖片上的預設位置。origin 為左上角起 14,14，arrow0 為右上角起 -20,15，arrow1 為右下角起 -20,-15，number 為右下角起 -30,-30，onlinemarker 和 sstpmarker 為左下角起 20,-15，sstpmessage 為左下角起 40,-15](../../../assets/image/balloon-default-position.svg)

直排（[vertical](vertical.md) 為 1）時，會配合文字行進方向變更如下。

| 項目 | 橫排 | 直排 |
|---|---|---|
| [validrect](validrect.left.md)（left, top, right, bottom） | 0, 0, 0, -15 | 15, 0, 0, 0（4 個都省略時） |
| [origin](origin.x.md)（x, y） | 14, 14 | -14, 14 |
| [arrow0](arrow0.x.md)（x, y） | -20, 15 | -15, -20 |
| [arrow1](arrow1.x.md)（x, y） | -20, -15 | 15, -20 |
| [onlinemarker](onlinemarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmarker](sstpmarker.x.md)（x, y） | 20, -15 | 15, 20 |
| [sstpmessage](sstpmessage.x.md)（x, y） | 40, -15 | 15, 40 |
| [number](number.x.md)（x, y） | -30, -30 | 30, -30 |

[clickwaitmarker](clickwaitmarker.x.md) 的位置與 arrow1 相同。

## 顏色的預設值

有些顏色項目在省略時會使用其他項目的顏色。例如，省略 [cursor.font.color](cursor.font.color.r.md) 時會使用 [font.color](font.color.r.md) 的顏色。<br />
這類項目應同時填寫 r、g、b 這 3 個值。只要填寫其中一個，未填寫的分量就會變成 0，而不是使用其他項目的值。
