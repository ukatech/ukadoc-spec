# menu.sidebar.color,顏色

**カテゴリ:** descript.txt

owner draw 選單的側邊欄背景色。沒有側邊欄圖片（[menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md)），且只指定了 [menu.sidebar.text](menu.sidebar.text.md) 或 [menu.sidebar.width](menu.sidebar.width.md) 時，整個側邊欄會以此顏色填滿。<br />
有圖片時，SSP 不會使用此設定，圖片未覆蓋的部分會以圖片邊緣的顏色（左下角的顏色；若在 [menu.sidebar.alignment](menu.sidebar.alignment.md) 中寫入 bottom，則為左上角的顏色）填滿。<br />
顏色可指定為色名（如 `red`）、`#RRGGBB` 或 `#RGB`（`#` 可省略）。<br />
也可以在 `menu.sidebar.color.r` / `menu.sidebar.color.g` / `menu.sidebar.color.b` 中寫入 0～255 的數值，分別指定紅、綠、藍色分量。

[也可寫在 ghost 側的 descript.txt 中](caption_override.md)。兩邊都寫入時，以 shell 側為優先。

**既定値:** 與 [menu.foreground.color](menu.foreground.color.md) 相同的顏色

**対応:** SSP
