# `\![lock,repaint]`

**カテゴリ:** Surface command

Stops repainting until `\![unlock,repaint]` is called.<br />
If `manual` is omitted, repainting automatically resumes at the end of the script.<br />
If `\![lock,repaint,manual]` is specified, repainting remains stopped until explicitly unlocked. \[2.5.16\]

**対応:** Materia / SSP / Ninix

## 記述例

```sakurascript
\s[0]\i[500]サーフェス0番のアニメーション500番を再生開始。\![lock,repaint]ここで、アニメーションの描画を停止。
```
