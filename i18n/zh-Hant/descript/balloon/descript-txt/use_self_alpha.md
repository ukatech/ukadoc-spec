# use_self_alpha,值

**カテゴリ:** descript.txt

指定 1 或 true 時，含透明度的圖片（帶有 Alpha 通道的 PNG）及具有 .pna 的 surface 會參照 Alpha 通道作為透明度。若 Alpha 通道和 .pna 都不存在，則採用以圖片左上角顏色作為鍵色的傳統行為。<br />
指定 full 時，除了上述行為外，沒有 Alpha 通道的 surface 也全部視為不透明（不以左上角的鍵色進行透明處理）。<br />
請注意，輸入框類型的 balloon 必須同時將 use_input_alpha 設為 1，才能變為半透明。<br />
此設定只能套用至整個 balloon，無法透過[個別指定](../balloonsoption/caption_override.md)覆寫。

**既定値:** 0

**対応:** SSP
