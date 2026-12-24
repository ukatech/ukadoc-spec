# sakura.balloon.offsetx,座標

**カテゴリ:** descript.txt

本體側 balloon 位置的 X 座標。<br />
在 offsetx / offsety 後面加上代表方向的單一字元，即可依 balloon 顯示的位置使用不同的值（僅限 SSP）。

- **offsetx / offsety**：未指定方向。未記載下列項目時使用的預設值。
- **offsetxl / offsetyl**：將 balloon 顯示在 shell 左側時。
- **offsetxr / offsetyr**：將 balloon 顯示在 shell 右側時。
- **offsetxc / offsetyc**：將 balloon 顯示在 shell 上方或下方時。兩種置中情況共用。
- **offsetxb / offsetyb**：將 balloon 顯示在 shell 下方時。用於上方和下方需要不同值的情況。

未記載時使用的值如下。X 座標與 Y 座標各自獨立決定。

- **沒有 offsetxb 時**：依 offsetxc → offsetx 的順序尋找。
- **沒有 offsetxc / offsetxl / offsetxr 時**：使用 offsetx。

顯示位置由 balloon 的 descript.txt 中的 [windowposition.x](../../balloon/descript-txt/windowposition.x.md)、shell 的 [sakura.balloon.alignment](sakura.balloon.alignment.md)，以及 Sakura Script 的 [`\![set,balloonalign,ID]`](../../../list/sakura-script/balloon-text/bang-set-balloonalign-ID.md) 決定。

**注意正負號。**X 座標的正方向在所有情況下都是靠近 shell 的方向，顯示在左側時向右為正，顯示在右側時**向左**為正（上方、下方則以向右為正）。Y 座標的正方向一律向下。<br />
但 0 的位置（基準）依方向而異。左右兩側的基準是 balloon 上緣與 shell 圖像上緣對齊的位置；上方的基準是 balloon 下緣接觸 shell 圖像上緣的位置；下方的基準是 balloon 上緣接觸 shell 圖像下緣的位置。

[也可寫在 ghost 側的 descript.txt](caption_override.md)。兩邊都有記載時，shell 側優先。

**既定値:** 0

**対応:** Materia / SSP / CROW
