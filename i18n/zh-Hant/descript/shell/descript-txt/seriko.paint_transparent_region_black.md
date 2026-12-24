# seriko.paint_transparent_region_black,數值

**カテゴリ:** descript.txt

針對顏色與圖片透明色（圖片左上角的顏色）相同，但依透明度值判定為不透明的區域之顯示設定。<br />
為 0 時，以指定的透明度顯示圖片原本的顏色（透明色）。<br />
為 1 時，先以黑色取代圖片顏色填滿，再以指定的透明度顯示。<br />
例如，指定 0 並為圖片準備全白的 pna 時，圖片會以原樣顯示，不使用透明色。

[也可寫在 ghost 側的 descript.txt](caption_override.md)。兩邊皆有設定時，以 shell 側為優先。

**既定値:** 1（[seriko.use_self_alpha](seriko.use_self_alpha.md) 為 1 或 full 時為 0）

**対応:** SSP
