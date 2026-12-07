# OnOffscreen

**カテゴリ:** 超出畫面與重疊事件

角色（surface）視窗部分或全部超出螢幕（工作區域）時觸發，即超出畫面。<br />
超出畫面的狀態變更時會逐次通知，因此也可設法偵測「不再超出畫面」。

- **Reference0**: ID \[`\1`\] ID \[`\1`\] ID ...<br />
  \[`\1`\] 是位元組值 1<br />
  例如：1 \[`\1`\] 2 表示 1 號視窗和 2 號視窗超出畫面。
- **Reference1**: 格式與 Reference0 相同，通知狀態變更前的值（即上一次事件觸發時的 Reference0）。
- **Reference2**: 由 `\![move]`、`\![moveasync]` 移動的角色中，出現在 Reference0 或 Reference1 的角色 ID（多個 ID 以 \[`\1`\] 分隔）。若變化與正在移動的角色（包括透過 `\![set,sticky-window]` 連動的搭檔）無關，例如拖曳、`\![set,position]`、切換 surface 等，則為空。\[2.9.45\]
- **Reference3**: 移動 Reference2 各角色的本 ghost 移動指令之 `--event=` ID（順序與 Reference2 相同；沒有 ID 的移動對應空元素）。可用作判斷要對哪個移動執行 `\![moveasync,cancel]` 的依據。\[2.9.45\]

`\![move]`、`\![moveasync]` 移動期間，約每 100 毫秒判定一次（未移動時約每 2 秒一次）。可在移動期間偵測重疊或超出畫面，並透過回應腳本中的 `\![moveasync,cancel]` 停止移動。\[2.9.45\]<br />
使用者設定（ghost.nomikire、ghost.nokasanari）停用事件時不會觸發，但若對 `\![move]`、`\![moveasync]` 加上 `--option=force-overlap-events`，則僅在此次移動進行期間，只對正在移動的 ghost 觸發（`#kasanari`、`#mikire` 的自動播放與屬性仍遵循設定）。\[2.9.45\]

**対応:** SSP / Ninix
