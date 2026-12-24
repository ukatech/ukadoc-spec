# menu.foreground.color,顏色

**カテゴリ:** descript.txt

owner draw 選單中，選取中（游標所在）項目的背景色。沒有圖片（[menu.foreground.bitmap.filename](menu.foreground.bitmap.filename.md)）時，使用此顏色填滿整個項目。<br />
有圖片時，SSP 不會使用此設定，而是以圖片邊緣的顏色（左下角的顏色；圖片靠下對齊時則為左上角的顏色）填滿圖片未覆蓋的部分。<br />
顏色可指定為色名（如 `red`）、`#RRGGBB` 或 `#RGB`（可省略 `#`）。<br />
也可以在 `menu.foreground.color.r` / `menu.foreground.color.g` / `menu.foreground.color.b` 中寫入 0～255 的數值，分別指定紅、綠、藍。

[也可以寫在 ghost 側的 descript.txt 中](caption_override.md)。兩邊都寫入時，shell 側優先。

**既定値:** OS 的選取項目（反白）顏色

**対応:** SSP
