# OnGamepadAxisMove

**カテゴリ:** Gamepad event

Occurs when the value of a gamepad analog stick or trigger changes significantly since the previous notification.<br />
Small fluctuations do not trigger the event. Values near the stick center or within the trigger's dead zone are automatically rounded to 0.<br />
The event always occurs when a stick or trigger returns to its center (neutral) position, regardless of the amount of change.<br />
Events from a physical gamepad are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] Axis events from the virtual gamepad (pad index 4) controlled by keys assigned through [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) occur only for the ghost to which the keys were assigned. Key input does not change values smoothly: sticks take one of -32767, 0, or 32767 (normalized values -1.0, 0.0, or 1.0), and triggers take either 0 or 255 (normalized values 0.0 or 1.0). The event occurs only when the value changes, including when a key is released and the value returns to 0.<br />
Axis events may occur frequently during stick operation, so consider rate limiting on the ghost side when performing expensive processing.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: [Axis name](caption_gamepad_axis.md).
- **Reference2**: Raw value (integer). The range depends on the baseware implementation.
- **Reference3**: Normalized value (decimal). The range is -1.0 to 1.0 for sticks and 0.0 to 1.0 for triggers. Normally, use this value.
- **Reference4**: \[2.9.45\] Input source. `xinput` for a physical gamepad, or `keyboard` for a key-assigned virtual gamepad.

**対応:** SSP 2.7.54
