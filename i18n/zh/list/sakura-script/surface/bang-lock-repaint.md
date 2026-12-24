# `\![lock,repaint]`

**カテゴリ:** surface 命令

停止重绘，直到调用 `\![unlock,repaint]`。<br />
省略 `manual` 时，脚本结束时会自动解除此停止状态。<br />
指定 `\![lock,repaint,manual]` 时，重绘会保持停止，直到显式解锁。\[2.5.16\]

**対応:** Materia / SSP / Ninix

## 記述例

```sakurascript
\s[0]\i[500]サーフェス0番のアニメーション500番を再生開始。\![lock,repaint]ここで、アニメーションの描画を停止。
```
