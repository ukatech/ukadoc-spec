# `\![gamepad,keyclear]`

**カテゴリ:** 遊戲手把指令

移除此 ghost 透過 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 指派的所有按鍵。正在按下的目標會先發生放開事件（按鈕為 `OnGamepadButtonUp`，軸為歸零的 `OnGamepadAxisMove`），接著發生 `OnGamepadDisconnected`。沒有指派時不執行任何操作。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
