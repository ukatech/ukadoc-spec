# OnGamepadAxisMove

**カテゴリ:** Gamepad events

Occurs when the value of a gamepad analog stick or trigger changes significantly since the previous notification.<br />
Small fluctuations do not trigger an event. Values near the center of a stick or within a trigger's dead zone are automatically rounded to 0.<br />
An event always occurs when a stick or trigger returns to its neutral position, regardless of the amount of change.<br />
Events from physical gamepads are broadcast simultaneously to all running ghosts.<br />
\[2.9.45\] Axis events from the virtual gamepad (pad index 4) controlled by keys assigned through [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) are sent only to the ghost that assigned the keys. Key input does not change values smoothly: stick values are -32767, 0, or 32767 (normalized to -1.0, 0.0, or 1.0), and trigger values are 0 or 255 (normalized to 0.0 or 1.0). Events occur only when a value changes, including when a key is released and the value returns to 0.<br />
Axis events may occur at high frequency while a stick is being operated, so consider rate limiting in the ghost when performing costly processing.

- **Reference0**: [Pad index](caption_gamepad_padindex.md).
- **Reference1**: [Axis name](caption_gamepad_axis.md).
- **Reference2**: Raw value (integer). The range depends on the baseware implementation.
- **Reference3**: Normalized value (decimal). The range is -1.0 to 1.0 for sticks and 0.0 to 1.0 for triggers. Use this value in most cases.
- **Reference4**: \[2.9.45\] Input source. `xinput` for physical gamepads and `keyboard` for the virtual gamepad controlled by key assignments.

**対応:** SSP 2.7.54
