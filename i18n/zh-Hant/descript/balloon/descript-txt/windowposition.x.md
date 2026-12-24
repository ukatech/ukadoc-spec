# windowposition.x,座標

**カテゴリ:** descript.txt

相對於 balloon 基本位置的 x 座標方向位置調整。<br />
可以像素為單位指定數值，或指定關鍵字。<br />
指定數值時，**無論 balloon 顯示在左側或右側，向右方向永遠為 +**。請注意，與 shell 的 [balloon.offsetx](../../shell/descript-txt/sakura.balloon.offsetx.md) 不同，顯示在右側時符號也不會反轉。<br />
指定 center（僅 SSP 中 top 也有相同效果）可固定在 shell 的中央上方。<br />
指定 bottom（僅 SSP）可固定在 shell 的中央下方。<br />
不接受上述以外的字串（如 left、right、free），並會將其視為 0。SSP 會在錯誤記錄中輸出警告。<br />
此外，僅 SSP 也可將此設定寫在 descript.txt 中。

在 descript.txt 中寫入 center、top、bottom 時，即使在[個別指定](../balloonsoption/caption_override.md)中寫入數值，也不會解除中央固定。

**既定値:** 0

**対応:** Materia / SSP / CROW
