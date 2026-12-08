# 关于手柄索引

所有事件的 Reference0 都会传入手柄索引。<br />
如果只考虑一台游戏手柄，可以忽略 Reference0（通常为 0）。<br />
\[2.9.45\] 使用[按键分配](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的 ghost 除了收到实体游戏手柄（0～3）的事件外，还会收到键盘虚拟游戏手柄（**4**）的事件。区分实体手柄和键盘时，可查看 Reference0 或各事件末尾的 Reference（实体手柄为 `xinput`，虚拟手柄为 `keyboard`）。5～7 保留供将来使用。
