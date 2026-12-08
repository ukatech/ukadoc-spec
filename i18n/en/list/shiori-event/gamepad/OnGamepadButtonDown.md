# OnGamepadButtonDown

**カテゴリ:** Gamepad event

Occurs when a gamepad button is pressed.<br />
Does not occur while the button is held down, only at the moment it is pressed.<br />
If multiple buttons change simultaneously, a separate event occurs for each button.<br />
Events from a physical gamepad are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] When a key assigned through [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) is pressed, the event occurs only for the ghost to which the key was assigned, as a button press on the virtual gamepad (pad index 4).

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: [Button name](caption_gamepad_button.md).
- **Reference2**: \[2.9.45\] Input source. `xinput` for a physical gamepad, or `keyboard` for a key-assigned virtual gamepad.

**対応:** SSP 2.7.54
