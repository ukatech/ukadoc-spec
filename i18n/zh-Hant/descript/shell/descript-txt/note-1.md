# 補充說明

## surface 的位置資訊

- **top**: 貼齊頂部顯示。
- **bottom**: 貼齊底部顯示。
- **free**: 自由移動。
- **osuwari,選項,…**: \[SSP 2.9.33\] 追隨其他視窗或畫面的矩形區域（坐下）。選項與 [`\![set,alignmenttodesktop,osuwari,…]`](../../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md) 相同，以逗號分隔多個 `--名前=値`。例：`sakura.seriko.alignmenttodesktop,osuwari,--target=active,--origin=tr,--x=-20,--y=-90,--xmove,--area=workarea,--side=bottom`

## balloon 的位置資訊

- **none**: 自動調整。若 balloon 的 [windowposition.x](../../balloon/descript-txt/windowposition.x.md) 為 center（top）或 bottom，則依其設定；若為數值，則 shell 的 X 座標位於畫面中央偏左時顯示於右側，偏右時顯示於左側。
- **left**: 一律顯示於左側。
- **right**: 一律顯示於右側。
- **top / center**: 一律顯示於頭上（中央）。 \[SSP\]
- **bottom**: 一律顯示於腳邊（中央）。 \[SSP\]

## 選單圖片的位置指定

以「任一對齊方向＋重複（平鋪）設定」的格式指定。<br />
例：lefttop<br />
例：leftbottom+repeat-x+repeat-y

- **lefttop**: \[background/foreground\]靠左上角對齊。
- **centertop**: \[background/foreground\]靠上緣中央對齊。 \[SSP\]
- **righttop**: \[background/foreground\]靠右上角對齊。
- **leftbottom**: \[background/foreground\]靠左下角對齊。 \[SSP\]
- **centerbottom**: \[background/foreground\]靠下緣中央對齊。 \[SSP\]
- **rightbottom**: \[background/foreground\]靠右下角對齊。 \[SSP\]

- **top**: \[sidebar\]靠上緣對齊。
- **bottom**: \[sidebar\]靠下緣對齊。

- **+repeat-x**: \[background/foreground\]在水平方向重複（平鋪）顯示圖片。 \[SSP 2.5.39\]
- **+repeat-y**: \[background/foreground/sidebar\]在垂直方向重複（平鋪）顯示圖片。 \[SSP 2.5.39\]

## 替換為標準選單的條件

在 SSP 中，符合下列任一條件時，會使用 `descript.txt` 的選單設定。

- 同時找到背景圖片（menu.background.bitmap.filename）與選取狀態圖片（menu.foreground.bitmap.filename）
- 背景與選取狀態的圖片都不存在，且同時寫入了 [menu.background.color](menu.background.color.md) 與 [menu.foreground.color](menu.foreground.color.md)
- 側邊欄圖片不存在，且寫入了 [menu.sidebar.color](menu.sidebar.color.md)

若皆不符合，且 SHIORI Resource 中也未定義選單，則會替換為 baseware 的標準選單。此時不僅圖片，圖片位置、文字色與分隔線顏色也都會變成標準設定，不使用 `descript.txt` 的設定。

## 圖示框線顏色的明度調整

以 sakura(kero/char\*).icon.frame.color.(r/g/b) 指定的顏色，不會直接用作記錄（發言歷史）視窗的框線顏色。<br />
顯示時會根據深色模式／淺色模式等視窗 UI 配色，經過提高或降低明度的運算。<br />
因此，建議指定盡可能接近未混色原色的值。（例：若要顯示紅色，可使用 RGB＝255,0,0 等）
