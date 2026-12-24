# paint_transparent_region_black,數值

**カテゴリ:** descript.txt

設定顏色為圖片透明色（圖片左上角的顏色），但依透明度值判定為不透明的區域之顯示方式。<br />
為 0 時，以指定的透明度顯示圖片原本的顏色（透明色）。<br />
為 1 時，以黑色取代圖片顏色填滿後，再以指定的透明度顯示。<br />
例如，指定為 0，並為圖片準備全白的 pna 時，圖片會以原樣顯示，不使用透明色。<br />
此設定只能套用至整個 balloon，無法透過[個別指定](../balloonsoption/caption_override.md)覆寫。

**既定値:** 1（若 [use_self_alpha](use_self_alpha.md) 為 1 或 full 則為 0）

**対応:** SSP
