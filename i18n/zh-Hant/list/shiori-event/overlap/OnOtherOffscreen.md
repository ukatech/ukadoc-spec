# OnOtherOffscreen

**カテゴリ:** 超出畫面與重疊事件

包含其他 ghost 在內的角色（surface）視窗部分或全部超出螢幕（工作區域）時觸發，即超出畫面。這是 OnOffscreen 的全域版本。<br />
超出畫面的狀態變更時會逐次通知，因此也可設法偵測「不再超出畫面」。<br />
請注意，自身的資訊也會一併通知。

- **Reference0**: Sakura 名稱/ID \[`\1`\] Sakura 名稱/ID \[`\1`\] Sakura 名稱/ID ...<br />
  \[`\1`\] 是位元組值 1<br />
  例如：Emily/1 \[`\1`\] 所長たん/0
- **Reference1**: 格式與 Reference0 相同，通知狀態變更前的值（即上一次事件觸發時的 Reference0）。
- **Reference2**: 由 `\![move]`、`\![moveasync]` 移動的角色中，出現在 Reference0 或 Reference1 的角色（Sakura 名稱/ID；多個角色以 \[`\1`\] 分隔，也包含其他 ghost 的移動）。若變化與正在移動的角色無關，則為空。\[2.9.45\]
- **Reference3**: Reference2 的各角色中，由接收事件的 ghost 自身移動的角色，其移動指令之 `--event=` ID（順序與 Reference2 相同；其他 ghost 的角色或沒有 ID 的移動對應空元素）。\[2.9.45\]

`\![move]`、`\![moveasync]` 移動期間，約每 100 毫秒判定一次（未移動時約每 2 秒一次）。可在移動期間偵測重疊或超出畫面，並透過回應腳本中的 `\![moveasync,cancel]` 停止移動。\[2.9.45\]<br />
使用者設定（ghost.nomikire、ghost.nokasanari）停用事件時不會觸發，但若對 `\![move]`、`\![moveasync]` 加上 `--option=force-overlap-events`，則僅在此次移動進行期間，只對正在移動的 ghost 觸發（`#kasanari`、`#mikire` 的自動播放與屬性仍遵循設定）。\[2.9.45\]

**対応:** SSP / Ninix
