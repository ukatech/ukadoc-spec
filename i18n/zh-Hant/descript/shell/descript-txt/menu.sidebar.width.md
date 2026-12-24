# menu.sidebar.width,數值

**カテゴリ:** descript.txt

owner draw 選單的側邊欄寬度（像素）。0 視同未指定。<br />
指定的值大於側邊欄圖片（[menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md)）時，多出的部分會以圖片邊緣的顏色填滿。沒有圖片也沒有 [menu.sidebar.text](menu.sidebar.text.md)，只指定此值時，會顯示指定寬度的純色側邊欄。

[也可寫在 ghost 側的 descript.txt 中](caption_override.md)。兩邊都寫入時，以 shell 側為優先。

**既定値:** 側邊欄圖片的寬度（沒有圖片而只有 [menu.sidebar.text](menu.sidebar.text.md) 時，為配合文字高度的寬度）

**対応:** SSP
