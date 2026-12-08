# `\![gamepad,keyclear]`

**カテゴリ:** ゲームパッドコマンド

このゴーストが [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) で割り当てたキーを、全て外す。押している最中のものは、解放（ボタンなら `OnGamepadButtonUp`、軸ならゼロ復帰の `OnGamepadAxisMove`）が発生し、そのあとに `OnGamepadDisconnected` が発生する。割り当てが無いときは何もしない。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
