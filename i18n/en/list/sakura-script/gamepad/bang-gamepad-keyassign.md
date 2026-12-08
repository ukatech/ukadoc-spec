# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** Gamepad command

Assigns a keyboard key to a button or axis on the virtual gamepad (pad index 4). Pressing or releasing the assigned key sends `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` only to this ghost. For an overview, see [Key assignment](notes_gamepad_keyassign.md).<br />
Only key input received by a ghost's window while any ghost running in SSP is in the foreground (has focus) is eligible. The assigned key no longer sends `OnKeyPress` to that ghost.<br />
Specifying the same key again replaces its assignment (if it is held down, the old assignment is released and the new one is pressed).<br />
Assignments are per ghost (SHIORI) session and are not saved. They are cleared when SHIORI is unloaded, so register them each time, for example in the response to [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) (a [ValueNotify header](../../../spec/shiori3/response.md), since it is a NOTIFY). This tag can also be executed in a NOTIFY. It is not executed in unauthorized SSTP (scripts sent from outside).<br />
If the specification is invalid (an unknown key name or assignment target, a key that cannot be assigned, or an axis with an invalid direction), nothing happens and a warning is recorded in the error log.

- **Key name**: The name of the key. A name from the [key name list](../../shiori-event/other/caption_keyname.md) (such as `w` `space` `return` `f5` `shift-left`, case-insensitive), or `vk:` followed by a decimal virtual key code (`vk:96` is `0` on the numeric keypad).
  - When two keys have the same name, such as `0`–`9` on the number row and numeric keypad, or `-` `.` `/` on the main keyboard and numeric keypad, the assignment applies to **both**. To assign only one, use `vk:`.
  - `shift` / `control` respond to both left and right keys. `shift-left` / `shift-right` / `control-left` / `control-right` respond only to the specified side. If both are assigned, the side-specific assignment takes precedence.
  - For keys that cannot be assigned, see [Key assignment](notes_gamepad_keyassign.md#割り当てできないキー).
- **Assignment target**: One of the following. Case-insensitive.
  - [Button name](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`. The button is held down while the key is pressed.
  - Stick axis and direction: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`. The trailing `+` / `-` indicates the direction the axis moves when the key is pressed (assign separate keys to the `-` and `+` directions). Omitting the direction is an error.
  - Trigger axis: `LeftTrigger` `RightTrigger` (the value is at its maximum while the key is pressed; `+` is optional, but `-` is an error).

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

Assigns `W` `A` `S` `D` to the left stick, `Space` to the `A` button, and left `Shift` to the `B` button. To assign the arrow keys in the same directions, add `up` `down` `left` `right` with the same assignment targets (multiple keys can be assigned to the same target).

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

Assigns only `0` on the numeric keypad to the `X` button (not `0` on the number row).
