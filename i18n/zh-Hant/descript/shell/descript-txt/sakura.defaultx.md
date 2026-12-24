# sakura.defaultx,X座標

**カテゴリ:** descript.txt

本體側（`\0`）預設位置的 X 座標。將 surface 的基準點（通常是 surface 的中央下方）放在此位置。\[2.9.13\]<br />
值的格式與意義（單位、座標系、負值、-- 的處理方式及失效條件）與 SHIORI 資源的 [sakura.defaultx](../../../list/shiori-resource/ghost/sakura.defaultx.md) 相同。<br />
優先順序為 SHIORI 資源＞shell 側的 descript.txt（此項目）＞ghost 側的 descript.txt。<br />
若同一個 descript.txt 中也記載了 [sakura.defaultleft](sakura.defaultleft.md)，則以此項目（defaultx）優先。

[也可寫在 ghost 側的 descript.txt](caption_override.md)。兩邊都有記載時，shell 側優先。

**既定値:** 無值（本體側放在主要螢幕工作區域的右下角）

**対応:** SSP
