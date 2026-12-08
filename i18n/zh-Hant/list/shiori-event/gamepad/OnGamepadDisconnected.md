# OnGamepadDisconnected

**カテゴリ:** 遊戲手把事件

遊戲手把中斷連接時發生。<br />
實體遊戲手把的事件會同時廣播給所有執行中的 ghost。<br />
\[2.9.45\] 對於[按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的虛擬遊戲手把（手把索引 4），在該 ghost 的最後一個指派被移除時，事件只會傳給該 ghost。

- **Reference0**: [手把索引](caption_gamepad_padindex.md)。
- **Reference1**: \[2.9.45\] 輸入來源。實體遊戲手把為 `xinput`，按鍵指派的虛擬遊戲手把為 `keyboard`。

**対応:** SSP 2.7.54
