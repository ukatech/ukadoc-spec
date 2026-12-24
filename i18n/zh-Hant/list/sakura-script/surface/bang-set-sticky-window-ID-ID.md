# `\![set,sticky-window,スコープID,スコープID,...]`

**カテゴリ:** surface 指令

拖曳指定 scope 的視窗或執行 move 標籤時，使這些視窗一起移動。<br />
例如指定 1,0 後，以滑鼠拖曳移動等操作時，`\0`（本體側）和 `\1`（搭檔側）的視窗會一起移動。

多次執行帶有不同 scope ID 的標籤，可以建立多個群組。<br />
例如：執行 `\![set,sticky-window,1,0]` `\![set,sticky-window,3,2]` 後，`\1` 與 `\0` 為一組，`\p[3]` 與 `\p[2]` 為一組。

至少需要 2 個 scope ID，只有 1 個或更少時不會有任何作用。數量沒有上限，但指定大量 ID 時會**非常**耗費資源，建議使用 2～3 個。<br />
執行包含已配對 scope ID 的標籤會發生錯誤。若要變更組合，請使用 `\![reset]` 標籤後再重新設定。

若 `\![set,alignmenttodesktop]` 等設定限制了視窗位置，則以該限制為優先，只有 X、Y 中可自由移動的方向會跟隨。<br />
即使用 `\![move]` 標籤移動群組內的其中一個視窗，其他視窗也會跟隨。<br />
但使用 move 標籤的 --option=ignore-sticky-window 可以單獨移動。

有效至 ghost 結束。

**対応:** SSP 2.3.77

## 記述例

```sakurascript
\![set,sticky-window,1,0]相方側が、本体側とセットで動く。
```

```sakurascript
\![set,sticky-window,0,1,2]本体側と相方側と3人目がセットで動く。
```

```sakurascript
\1\![move,--X=40,--Y=100,--base=0]相方側の左上を、本体側の左上に合わせた後、右へ40pixel下へ100pixel移動させる。\![set,sticky-window,1,0]その状態で、相方側と本体側をセットで動くようにする。
```
