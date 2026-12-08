# `\![gamepad,keyclear]`

**カテゴリ:** Gamepad commands

Removes all keys assigned by this ghost with [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md). Any keys currently held are released (generating `OnGamepadButtonUp` for buttons or `OnGamepadAxisMove` with a return to zero for axes), followed by `OnGamepadDisconnected`. Does nothing if there are no assignments.

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
