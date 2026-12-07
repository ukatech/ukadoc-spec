# OnOtherOverlap

**カテゴリ:** 超出畫面・重疊事件

包括其他 ghost 在內，所有執行中的角色（surface）視窗重疊時觸發。是 OnOverlap 的全域版本。<br />
重疊狀態改變時會逐次通知，因此只要適當處理，也能偵測到「不再重疊」。<br />
請注意，自身的資訊也會一併通知。

- **Reference0**: Sakura名稱/ID-Sakura名稱/ID \[`\1`\] Sakura名稱/ID-Sakura名稱/ID \[`\1`\] Sakura名稱/ID-Sakura名稱/ID ...<br />
  \[`\1`\] 是位元組值 1<br />
  例：Emily/0-マリ/1 \[`\1`\] マリ/0-所長たん/1
- **Reference1**: 以與 Reference0 相同的格式通知狀態改變前的資訊（即前一次事件發生時的 Reference0）。
- **Reference2**: 由 `\![move]`・`\![moveasync]` 移動的角色中，出現在 Reference0 或 Reference1 的角色（Sakura名稱/ID；多個角色以 \[`\1`\] 分隔，也包含其他 ghost 的移動）。不涉及移動中角色的變化則為空。\[2.9.45\]
- **Reference3**: Reference2 的各個角色中，接收事件的 ghost 自身所控制的移動，其 `--event=` ID（順序與 Reference2 相同；其他 ghost 的角色或沒有 ID 的移動為空元素）。\[2.9.45\]

`\![move]`・`\![moveasync]` 執行期間約每 100 毫秒判定一次（未執行時約每 2 秒判定一次）。可在移動期間偵測重疊或超出畫面，並透過回應腳本中的 `\![moveasync,cancel]` 停止移動。\[2.9.45\]<br />
被使用者設定（ghost.nomikire・ghost.nokasanari）停用時不會觸發，但若為 `\![move]`・`\![moveasync]` 加上 `--option=force-overlap-events`，則僅在該移動執行期間，對控制移動的 ghost 觸發（`#kasanari`・`#mikire` 的自動播放和屬性仍依設定執行）。\[2.9.45\]

**対応:** SSP / Ninix
