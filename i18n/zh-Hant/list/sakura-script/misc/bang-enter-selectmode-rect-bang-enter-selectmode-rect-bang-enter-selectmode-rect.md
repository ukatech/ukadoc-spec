# `\![enter,selectmode,モード(rect),左,上,右,下]\![enter,selectmode,モード(rect),当たり判定名]\![enter,selectmode,モード(rect)]`

**カテゴリ:** 未分類指令

啟動選取模式。執行後也會顯示透明部分，可透過拖曳滑鼠指定區域。<br />
執行後會執行 [OnSelectModeBegin](../../shiori-event/select-region-mode/OnSelectModeBegin.md)。另請參閱 OnSelectModeMouseUp、OnSelectModeMouseDown、OnSelectModeCancel、OnSelectModeComplete。<br />
目前只能指定表示矩形選取模式的 "rect"。未指定時也會視為指定 rect。<br />
可在模式之後指定選取範圍的初始位置。請輸入座標，或輸入要設為相同大小的碰撞判定名稱。省略時會以未選取任何範圍的狀態開始。<br />
此模式期間不會重新繪製 surface。即使執行 Sakura Script（`\s[ID]`）或 dressup，畫面也不會改變，但變更已經套用，並會在執行 `\![leave,selectmode]` 時繪製。

持續有效至 ghost 結束。

**対応:** SSP

## 記述例

```sakurascript
\![enter,selectmode,rect,head]セレクトモードを開始する。判定名headの範囲が初期選択されている。
```
