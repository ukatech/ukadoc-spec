# OnOverlap

**カテゴリ:** 超出畫面・重疊事件

角色（surface）的視窗重疊時觸發。<br />
重疊狀態改變時會逐次通知，因此只要適當處理，也能偵測到「不再重疊」。

- **Reference0**: ID-ID \[`\1`\] ID-ID \[`\1`\] ID-ID ...<br />
  \[`\1`\] 是位元組值 1<br />
  例：0-1 \[`\1`\] 0-2 表示 0 號視窗與 1 號視窗、0 號視窗與 2 號視窗分別重疊。
- **Reference1**: 以與 Reference0 相同的格式通知狀態改變前的資訊（即前一次事件發生時的 Reference0）。
- **Reference2**: 由 `\![move]`・`\![moveasync]` 移動的角色中，出現在 Reference0 或 Reference1 的角色 ID（多個 ID 以 \[`\1`\] 分隔）。不涉及移動中角色（包括透過 `\![set,sticky-window]` 連動的另一個角色）的變化（如拖曳、`\![set,position]`、surface 切換等）則為空。\[2.9.45\]
- **Reference3**: 此 ghost 自身控制 Reference2 各角色移動時所指定的 `--event=` ID（順序與 Reference2 相同；沒有 ID 的移動為空元素）。可用來判斷要對哪個移動執行 `\![moveasync,cancel]`。\[2.9.45\]

`\![move]`・`\![moveasync]` 執行期間約每 100 毫秒判定一次（未執行時約每 2 秒判定一次）。可在移動期間偵測重疊或超出畫面，並透過回應腳本中的 `\![moveasync,cancel]` 停止移動。\[2.9.45\]<br />
被使用者設定（ghost.nomikire・ghost.nokasanari）停用時不會觸發，但若為 `\![move]`・`\![moveasync]` 加上 `--option=force-overlap-events`，則僅在該移動執行期間，對控制移動的 ghost 觸發（`#kasanari`・`#mikire` 的自動播放和屬性仍依設定執行）。\[2.9.45\]

**対応:** SSP / Ninix
