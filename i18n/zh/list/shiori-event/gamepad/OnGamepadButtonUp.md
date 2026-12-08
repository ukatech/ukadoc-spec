# OnGamepadButtonUp

**カテゴリ:** 游戏手柄事件

游戏手柄按钮松开的瞬间触发。<br />
多个按钮同时发生变化时，每个按钮分别触发事件。<br />
实体游戏手柄的事件会同时广播给所有运行中的 ghost。<br />
\[2.9.45\] 松开通过[按键分配](../../sakura-script/gamepad/notes_gamepad_keyassign.md)分配的按键时，视为虚拟游戏手柄（手柄索引 4）的按钮被松开，仅在分配了按键的 ghost 中触发。当 SSP 无法收到已按下按键的释放事件时（例如切换到其他应用），也会以相同方式触发。

- **Reference0**: [手柄索引](caption_gamepad_padindex.md)。
- **Reference1**: [按钮名称](caption_gamepad_button.md)。
- **Reference2**: \[2.9.45\] 输入来源。实体游戏手柄为 `xinput`，按键分配的虚拟游戏手柄为 `keyboard`。

**対応:** SSP 2.7.54
