# `\![lock,repaint]`

**カテゴリ:** surface 指令

停止重新繪製，直到呼叫 `\![unlock,repaint]` 為止。<br />
省略 `manual` 時，停止狀態會在指令碼結尾自動解除。<br />
指定 `\![lock,repaint,manual]` 時，會保持停止狀態，直到明確執行 unlock 為止。\[2.5.16\]

**対応:** Materia / SSP / Ninix

## 記述例

```sakurascript
\s[0]\i[500]サーフェス0番のアニメーション500番を再生開始。\![lock,repaint]ここで、アニメーションの描画を停止。
```
