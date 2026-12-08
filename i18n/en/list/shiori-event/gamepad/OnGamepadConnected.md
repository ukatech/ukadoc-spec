# OnGamepadConnected

**カテゴリ:** Gamepad events

Occurs when a gamepad is connected. It also occurs if the gamepad was already connected when SSP started.<br />
Events from physical gamepads are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] For the [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) virtual gamepad (pad index 4), this event occurs only for the ghost that assigns its first key.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: \[2.9.45\] Input source. `xinput` for physical gamepads and `keyboard` for the virtual gamepad controlled by key assignments.

**対応:** SSP 2.7.54
