# `\![gamepad,keyclear]`

**カテゴリ:** 遊戲控制器指令

移除此 ghost 透過 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 指派的所有按鍵。若有按鍵正被按下，會觸發放開事件（按鈕為 `OnGamepadButtonUp`，軸為歸零的 `OnGamepadAxisMove`），之後會觸發 `OnGamepadDisconnected`。沒有任何指派時則不執行任何動作。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
