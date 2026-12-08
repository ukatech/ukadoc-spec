# OnGamepadButtonUp

**カテゴリ:** Gamepad event

Occurs when a gamepad button is released.<br />
If multiple buttons change simultaneously, a separate event occurs for each button.<br />
Events from a physical gamepad are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] When a key assigned through [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) is released, the event occurs only for the ghost to which the key was assigned, as a button release on the virtual gamepad (pad index 4). It also occurs in the same way when SSP stops receiving the release of a held key, such as when switching to another application.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: [Button name](caption_gamepad_button.md).
- **Reference2**: \[2.9.45\] Input source. `xinput` for a physical gamepad, or `keyboard` for a key-assigned virtual gamepad.

**対応:** SSP 2.7.54
