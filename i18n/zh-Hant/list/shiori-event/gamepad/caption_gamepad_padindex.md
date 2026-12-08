# 關於手把索引

所有事件的 Reference0 都會傳入手把索引。<br />
若只考慮使用一支遊戲手把，可以忽略 Reference0（通常為 0）。<br />
\[2.9.45\] 使用[按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的 ghost 除了會收到實體遊戲手把（0～3）的事件，也會收到鍵盤虛擬遊戲手把（**4**）的事件。要區分實體手把和鍵盤時，請查看 Reference0 或各事件最後的 Reference（實體手把為 `xinput`，虛擬手把為 `keyboard`）。5～7 保留供未來使用。
