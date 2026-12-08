# `\![gamepad,keyclear]`

**カテゴリ:** Gamepad command

Removes all key assignments made by this ghost using [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md). Any keys currently held down are released (triggering `OnGamepadButtonUp` for buttons or `OnGamepadAxisMove` with a return to zero for axes), followed by `OnGamepadDisconnected`. If there are no assignments, nothing happens.

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
