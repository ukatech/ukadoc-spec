# vertical,0/1

**カテゴリ:** descript.txt

指定為 1 時，此 balloon 的文字會以日文直書顯示（文字由上往下排列，列由右往左排列）。

使用直書時，descript.txt 中座標指定的意義會如下改變。座標本身仍以 balloon 圖片的左上角為原點。

- origin.x … *第 1 列的右端*。列從此處向左排列。通常不指定，而是交由 validrect 的定義決定。
- origin.y … 文字排列的起始位置（第 1 個字的上端）。通常不指定，而是交由 validrect 的定義決定。
- validrect … 不變。允許繪製文字的範圍。
- 換行位置以 [wordwrappoint.y](wordwrappoint.y.md) 指定。wordwrappoint.x 會被忽略。
- SSTP 訊息的顯示結束位置以 [sstpmessage.yb](sstpmessage.yb.md) 指定。sstpmessage.xr 會被忽略。
- [number.y](number.y.md)（＝number.yb） … 計數器數值的*下端*。數值從此處向上延伸。[number.x](number.x.md)（＝number.xr）則是放置數值的列的位置。

對於 origin.x 和 number.x 這類希望以右端為基準的座標，可以依照 [\*1](../index.md#balloon設定) 的規則寫成負值（例如：origin.x,-14 表示從 balloon 圖片的右端算起 14 像素）。

系統會自動使用指定字型名稱的直書用變體（字型名稱開頭加上 @）。<br />
若指定的字型沒有直書用變體（例如放在 balloon 資料夾中的字型檔或西文字型），系統會自動替換為環境中標準黑體的直書用變體。

此外，請注意以下項目會依「以文字排列方向為基準的方向」運作，而非依「螢幕上的方向」運作。

- `\f[align,～]` 會設定列內的文字對齊方式（left＝靠上、right＝靠下），`\f[valign,～]` 則會設定列寬方向的對齊方式（top＝靠右、bottom＝靠左）。
- arrow0（向上捲動）和 arrow1（向下捲動）在意義上分別會變成向右及向左捲動。圖片和位置須由 balloon 端準備。
- 底線（font.underline、`\f[underline,true]` 及錨點底線）會畫在列的右側。

限制是 SSTP 標記的傳送來源顯示和 network update 的進度顯示也會以直書繪製。輸入框（communicatebox）則維持橫書。

也可以在 balloon 各個 surface 的 [balloon(s/k)\*s.txt](../balloonsoption/index.md) 中指定，但如果在同一個 balloon 內依 surface 切換直書與橫書，切換前顯示的文字版面會錯亂。

如果只透過[個別指定](../balloonsoption/caption_override.md)設為直書，位置的預設值不會切換為直書用的值。位置項目也須寫入個別指定。

**既定値:** 0（橫書）

**対応:** SSP 2.8.80
