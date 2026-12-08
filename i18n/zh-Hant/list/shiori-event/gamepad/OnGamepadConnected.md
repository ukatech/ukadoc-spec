# OnGamepadConnected

**カテゴリ:** 遊戲手把事件

遊戲手把連線時觸發。SSP 啟動時若已連線也會觸發。<br />
實體遊戲手把的事件會同時廣播給所有執行中的 ghost。<br />
\[2.9.45\] 對於[按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的虛擬遊戲手把（手把索引 4），在該 ghost 指派第一個按鍵時，僅對該 ghost 觸發。

- **Reference0**: [手把索引](caption_gamepad_padindex.md)。
- **Reference1**: \[2.9.45\] 輸入來源。實體遊戲手把為 `xinput`，按鍵指派的虛擬遊戲手把為 `keyboard`。

**対応:** SSP 2.7.54
