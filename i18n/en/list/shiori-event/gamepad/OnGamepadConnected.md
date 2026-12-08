# OnGamepadConnected

**カテゴリ:** Gamepad event

Occurs when a gamepad is connected. Also occurs if the gamepad was already connected when SSP started.<br />
Events from a physical gamepad are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] For the [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) virtual gamepad (pad index 4), the event occurs only for the ghost when its first key is assigned.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: \[2.9.45\] Input source. `xinput` for a physical gamepad, or `keyboard` for a key-assigned virtual gamepad.

**対応:** SSP 2.7.54
