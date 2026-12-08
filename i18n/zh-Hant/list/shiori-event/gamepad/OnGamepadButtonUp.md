# OnGamepadButtonUp

**カテゴリ:** 遊戲手把事件

遊戲手把按鈕放開的瞬間發生。<br />
多個按鈕同時變化時，每個按鈕會分別觸發事件。<br />
實體遊戲手把的事件會同時廣播給所有執行中的 ghost。<br />
\[2.9.45\] 放開透過[按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)指派的按鍵時，會視為虛擬遊戲手把（手把索引 4）的按鈕被放開，事件只會傳給指派了按鍵的 ghost。SSP 無法收到按住的按鍵放開訊息時（例如切換至其他應用程式），也會以相同形式觸發事件。

- **Reference0**: [手把索引](caption_gamepad_padindex.md)。
- **Reference1**: [按鈕名稱](caption_gamepad_button.md)。
- **Reference2**: \[2.9.45\] 輸入來源。實體遊戲手把為 `xinput`，按鍵指派的虛擬遊戲手把為 `keyboard`。

**対応:** SSP 2.7.54
