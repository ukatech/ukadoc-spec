# seriko.overlap.ratio,縮小率

**カテゴリ:** descript.txt

用於整體的畫面外與重疊判定的矩形（重疊判定範圍）縮小率。影響 [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md)，以及 `#kasanari`、`#mikire`、`#mikirezu` 的判定。不影響滑鼠碰撞判定（collision）。<br />
值為整數百分比。保持 surface 實際繪製矩形（排除透明部分的外框；小於 50 像素時為包含動畫的外框）的中心位置，將寬度和高度乘以相同的比率。`100` 表示不縮小，超過 `100` 則會擴大（適用於希望將陰影或光暈也納入判定的情況）。<br />
有效值為 `10` 以上、`200` 以下的整數。範圍外或非整數的值（如 `80.5`、`80%`）會被忽略，並在錯誤日誌中輸出警告。<br />
除了整體設定外，也可以加上 `sakura.`（本體側）、`kero.`（搭檔側）、`char*.`（第 2 位以後的搭檔側）前綴，個別指定各 scope（[sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)、[kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md)、[char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md)）。

也可以寫在 ghost 側的 descript.txt 中。優先順序與 [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) 相同，後讀取的設定優先。<br />
※ghost 側整體設定＜ghost 側各 scope 個別設定＜此設定＜shell 側各 scope 個別設定（如 [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)）<br />
在 shell 側寫入整體設定時，先前寫入的各 scope 個別設定（包含 ghost 側的設定）會被清除。

**既定値:** 80（與以往的判定相同）

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
