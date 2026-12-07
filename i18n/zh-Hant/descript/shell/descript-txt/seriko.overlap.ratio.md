# seriko.overlap.ratio,縮小率

**カテゴリ:** descript.txt

用於判定整體超出畫面或重疊的矩形（重疊判定範圍）的縮小率。影響 [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md) 以及 `#kasanari`、`#mikire`、`#mikirezu` 的判定。不影響滑鼠碰撞判定（collision）。<br />
值為整數百分比。在保持 surface 實際繪製矩形（不含透明部分的外框；小於 50 像素時為包含動畫的外框）中心不變的情況下，將寬度與高度乘以相同的比例。`100` 表示不縮小，超過 `100` 則會擴大（適用於希望將陰影或光暈也納入判定的情況）。<br />
有效值為 `10` 以上、`200` 以下的整數。超出範圍或非整數的值（如 `80.5`、`80%`）會被忽略，並在錯誤日誌中輸出警告。

也可寫在 ghost 端的 descript.txt 中。優先順序與 [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) 相同，後讀取的設定優先。<br />
※ghost 端整體指定＜ghost 端個別 scope 指定＜本設定＜shell 端個別 scope 指定（如 [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)）<br />
在 shell 端寫入整體指定時，先前寫入的個別 scope 指定（包括 ghost 端的設定）會被清除。

**既定値:** 80

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
