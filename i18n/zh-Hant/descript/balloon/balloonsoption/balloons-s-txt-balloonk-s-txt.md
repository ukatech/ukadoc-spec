# balloons\*s.txt/balloonk\*s.txt

## 概要

針對 balloon 的各個 surface（balloons0.png、balloonk0.png、...）及輸入框的個別設定檔。<br />
以 descript.txt 中的設定為預設設定，在此設定相同項目時，只會覆寫設定過的項目。套用順序與例外請參閱[透過個別指定覆寫](caption_override.md)。

每個 surface 可準備一個檔案（例如 balloons0.png 對應 balloons0s.txt。請注意檔名末尾的 s）。

基本上所有項目都可設定，但 name、dpi 等與整個 balloon 相關的設定[不能用於個別指定](caption_override.md#個別指定では使われない項目)。<br />
另外，為了調整相對於 shell 側 surface 的顯示位置，新增了 windowposition.x、windowposition.y 設定（僅 SSP 也可在 descript.txt 中設定）。

用於多行輸入框的 balloonc5.png(SSP 2.9.10) 中，balloonc5s.txt 的 communicatebox.x/y/width/height 範圍包含輸入欄及其下方的按鈕列。<br />
此範圍不會繼承 descript.txt 側的值（供單行輸入框使用）。若未在 balloonc5s.txt 中指定，範圍為距離圖片四邊向內 8 像素。<br />
文字大小依照 balloonc5s.txt 的 font.height（省略時使用 descript.txt 的 font.height），字型與顏色則依照 communicatebox.font.name/font.color/background.color。

**対応:** Materia / SSP / CROW
