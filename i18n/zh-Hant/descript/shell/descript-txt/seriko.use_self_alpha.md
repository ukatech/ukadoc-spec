# seriko.use_self_alpha,值

**カテゴリ:** descript.txt

指定 1 或 true 時，對具有透明度的圖片（附帶 Alpha 通道的 PNG）以及具有 .pna 的圖片，參照 Alpha 通道作為透明度使用。若 Alpha 通道與 .pna 皆不存在，則採用以圖片左上角顏色為鍵色的既有行為。<br />
指定 full 時，除上述行為外，也將所有沒有 Alpha 通道的圖片視為不透明（不使用左上角的鍵色作為透明色）。

[也可寫在 ghost 側的 descript.txt](caption_override.md)。兩邊皆有設定時，以 shell 側為優先。

**既定値:** 0

**対応:** SSP
