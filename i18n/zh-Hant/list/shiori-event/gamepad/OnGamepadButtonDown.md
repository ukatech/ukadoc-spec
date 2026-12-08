# OnGamepadButtonDown

**カテゴリ:** 遊戲手把事件

按下遊戲手把按鈕的瞬間觸發。<br />
持續按住按鈕時不會觸發（僅在按下的瞬間觸發）。<br />
多個按鈕同時變化時，會針對各按鈕分別觸發事件。<br />
實體遊戲手把的事件會同時廣播給所有執行中的 ghost。<br />
\[2.9.45\] 按下透過[按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)所指派的按鍵時，會視為按下虛擬遊戲手把（手把索引 4）的按鈕，僅對指派該按鍵的 ghost 觸發。

- **Reference0**: [手把索引](caption_gamepad_padindex.md)。
- **Reference1**: [按鈕名稱](caption_gamepad_button.md)。
- **Reference2**: \[2.9.45\] 輸入來源。實體遊戲手把為 `xinput`，按鍵指派的虛擬遊戲手把為 `keyboard`。

**対応:** SSP 2.7.54
