# OnGamepadButtonDown

**カテゴリ:** Gamepad events

Occurs when a gamepad button is pressed.<br />
It does not occur while the button is held down, only when it is initially pressed.<br />
If multiple buttons change at the same time, a separate event occurs for each button.<br />
Events from physical gamepads are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] When a key assigned through [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) is pressed, an event occurs as if a button on the virtual gamepad (pad index 4) were pressed. It is sent only to the ghost that assigned the key.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: [Button name](caption_gamepad_button.md).
- **Reference2**: \[2.9.45\] Input source. `xinput` for physical gamepads and `keyboard` for the virtual gamepad controlled by key assignments.

**対応:** SSP 2.7.54
