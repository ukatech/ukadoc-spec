# `\![gamepad,keyunassign,キー名]`

**カテゴリ:** Gamepad commands

Removes a key assigned with [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md). If the key is currently held, its assignment is released (generating `OnGamepadButtonUp` for a button or `OnGamepadAxisMove` with a return to zero for an axis). When the last assignment is removed, `OnGamepadDisconnected` is also generated.<br />
Does nothing for unassigned keys, keys that cannot be assigned, or unknown key names.

- **Key name**: Same format as [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md). When two keys have the same name (such as `0` on the number row and numeric keypad), both are removed.

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyunassign,space]
```
