# `\![gamepad,keyunassign,キー名]`

**カテゴリ:** ゲームパッドコマンド

[`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) で割り当てたキーを外す。そのキーを押している最中なら、その割り当て先の解放（ボタンなら `OnGamepadButtonUp`、軸ならゼロ復帰の `OnGamepadAxisMove`）が発生する。最後の割り当てを外したときは、`OnGamepadDisconnected` も発生する。<br />
割り当てていないキー、割り当てできないキー、未知のキー名は、何もしない。

- **キー名**: [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) と同じ書式。同じ名前のキーが2つあるときは（数字行とテンキーの `0` など）、両方を外す。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyunassign,space]
```
