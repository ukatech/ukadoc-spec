# OnMoveComplete

**カテゴリ:** surface 事件

對 `\![move]`、`\![moveasync]`（SSTP 的 `EXECUTE MoveAsync` 也相同）以 `--event=` 或 `--async=`（意義相同）指定 ID 時，會在該移動結束時觸發。<br />
未指定 ID 時不會觸發。<br />
事件會帶入移動結束的結果（完成或中斷）、結束時的位置、剩餘移動量及經過時間。<br />
ID 不以 `On` 開頭時，會觸發此 `OnMoveComplete`，ID 會帶入 Reference0。ID 以 `On` 開頭時，會以該 ID 作為事件名稱觸發（Reference0 會帶入 ID）。<br />
無論抵達目的地或中途停止，都只觸發一次事件，結果由 Reference2 區分。

- **Reference0**：以 `--event=`、`--async=` 指定的 ID。
- **Reference1**：移動的角色的 scope 編號。
- **Reference2**：結果。`complete`（已抵達目的地；沒有位移或立即完成的移動也屬於此類）或 `canceled`（被 `\![moveasync,cancel]` 停止、被相同的移動取代，或角色視窗不存在）。
- **Reference3**：結束時的 X 座標。為移動的角色之 surface 圖像外接框左邊緣，使用與 `--base=global` 相同的座標系。視窗不存在時為空。
- **Reference4**：結束時的 Y 座標（同樣是上邊緣）。視窗不存在時為空。
- **Reference5**：剩餘 X 移動量（像素；帶正負號；「原本的目標 − 實際位置」）。`complete` 時為 0。視窗不存在時為空。
- **Reference6**：剩餘 Y 移動量。
- **Reference7**：從開始移動起經過的毫秒數。

`\![move]`（同步）會在此事件處理結束後，才繼續執行暫停的腳本。繼續執行後的腳本可以讀取事件處理時記錄在變數中的結果。但同步時事件以通知形式傳送，因此不會播放回應腳本。<br />
`\![moveasync]` 會與一般事件相同，播放回應腳本（可以在抵達時讓角色說話）。<br />
因 ghost 結束或切換 shell 而捨棄移動時，不會觸發。

後續移動可用 `--base=me`（相對於移動角色自身的座標）撰寫。若要從停止位置直接移動剩餘距離，將 Reference5、Reference6 分別帶入 `--X=`、`--Y=`。若要沿牆滑行，則將 `--X=0`，只在垂直方向移動。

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
