# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** Gamepad commands

Assigns a keyboard key to a button or axis on the virtual gamepad (pad index 4). Pressing and releasing the assigned key sends `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` events only to this ghost. For an overview, see [Key assignments](notes_gamepad_keyassign.md).<br />
Specifying the same key again replaces its assignment (if the key is pressed, the old assignment is released and the new assignment is pressed).<br />
Assignments are stored per ghost (SHIORI) session and are not saved. They are cleared when SHIORI is unloaded, so register them each time, for example in the response to [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) (using the [ValueNotify header](../../../spec/shiori3/response.md), since it is a NOTIFY). This tag can also be executed in a NOTIFY. It is not executed in unauthorized SSTP scripts (scripts sent from outside).<br />
If the specification is invalid (an unknown key name or assignment target, a key that cannot be assigned, or an axis with an invalid side), the tag does nothing and records a warning in the error log.

- **Key name**: The name of the key. Use a name from the [key name list](../../shiori-event/other/caption_keyname.md) (such as `w` `space` `return` `f5` `shift-left`; case-insensitive), or `vk:` followed by a decimal virtual key code (`vk:96` is `0` on the numeric keypad).
  - When two keys have the same name, such as `0`–`9` on the number row and numeric keypad or `-` `.` `/` on the main keyboard and numeric keypad, **both** are assigned. To assign only one, specify it with `vk:`.
  - `shift` / `control` respond to either the left or right key. `shift-left` / `shift-right` / `control-left` / `control-right` respond only to the specified side. When both are assigned, the side-specific assignment takes precedence.
  - For keys that cannot be assigned, see [Key assignments](notes_gamepad_keyassign.md#割り当てできないキー).
- **Assignment target**: One of the following. Case-insensitive.
  - [Button name](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`. The button is pressed while the key is held.
  - Stick axis and side: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`. The trailing `+` / `-` indicates the direction in which the axis moves when the key is pressed (assign the `-` and `+` sides to separate keys). Omitting the side is an error.
  - Trigger axis: `LeftTrigger` `RightTrigger` (the value is at its maximum while the key is held; `+` is optional, but `-` is an error).

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

Assigns `W` `A` `S` `D` to the left stick, `Space` to the `A` button, and left `Shift` to the `B` button. To also assign the arrow keys in the same directions, add `up` `down` `left` `right` with the same assignment targets (multiple keys can be assigned to the same target).

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

Assigns only `0` on the numeric keypad to the `X` button (not `0` on the number row).
