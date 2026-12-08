# OnGamepadDisconnected

**カテゴリ:** 游戏手柄事件

游戏手柄断开连接时触发。<br />
实体游戏手柄的事件会同时广播给所有运行中的 ghost。<br />
\[2.9.45\] 对于[按键分配](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的虚拟游戏手柄（手柄索引 4），在移除该 ghost 的最后一个按键分配时，仅在该 ghost 中触发。

- **Reference0**: [手柄索引](caption_gamepad_padindex.md)。
- **Reference1**: \[2.9.45\] 输入来源。实体游戏手柄为 `xinput`，按键分配的虚拟游戏手柄为 `keyboard`。

**対応:** SSP 2.7.54
