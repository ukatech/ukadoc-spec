# OnMoveComplete

**カテゴリ:** surface 事件

以 `--event=` 或 `--async=`（兩者意義相同）為 `\![move]`・`\![moveasync]` 指定 ID 時，該移動結束時觸發（SSTP 的 `EXECUTE MoveAsync` 也相同）。<br />
未指定 ID 時不會觸發。<br />
ID 不以 `On` 開頭時，會觸發此 `OnMoveComplete`，ID 放在 Reference0 中。ID 以 `On` 開頭時，會以該 ID 作為事件名稱觸發（ID 也放在 Reference0 中）。<br />
無論是抵達目的地或途中停止，都只會觸發一個事件，結果以 Reference2 區分。

- **Reference0**: 以 `--event=`・`--async=` 指定的 ID。
- **Reference1**: 移動的角色的 scope 編號。
- **Reference2**: 結果。`complete`（已抵達目的地；不產生位移或立即完成的移動也是此值）或 `canceled`（被 `\![moveasync,cancel]` 停止、被相同移動取代，或角色視窗不存在）。
- **Reference3**: 結束時的 X 座標。為移動角色的 surface 圖像外接框左緣，座標系與 `--base=global` 相同。視窗不存在時為空。
- **Reference4**: 結束時的 Y 座標（同樣為外接框上緣）。視窗不存在時為空。
- **Reference5**: 剩餘 X 移動量（像素，帶正負號，為「原目標位置 − 實際位置」）。`complete` 時為 0。視窗不存在時為空。
- **Reference6**: 剩餘 Y 移動量。
- **Reference7**: 從開始移動起經過的毫秒數。

在 `\![move]`（同步）中，此事件處理結束後，暫停的腳本才會繼續執行。繼續執行的腳本可以讀取事件處理時記錄在變數中的結果。但同步時事件以通知形式傳送，因此不會播放回應腳本。<br />
在 `\![moveasync]` 中，回應腳本會與一般事件一樣播放（可讓角色抵達後說話）。<br />
因 ghost 結束或切換 shell 而捨棄移動時，不會觸發。

後續移動可以用 `--base=me`（相對於移動角色自身的座標）編寫。若要從停止位置直接走完剩餘距離，將 Reference5・Reference6 分別填入 `--X=`・`--Y=`。若要沿牆滑動，則設為 `--X=0`，只沿垂直方向移動。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\0\![moveasync,--X=1000,--Y=300,--base=global,--time=3000,--event=MV1]歩いて行く。
```

```
OnMoveComplete
{
	if reference0 == 'MV1' && reference2 == 'canceled' {
		'\0\![moveasync,--base=me,--X=' + reference5 + ',--Y=' + reference6 + ',--time=1000,--event=MV1]'
	}
}
```
