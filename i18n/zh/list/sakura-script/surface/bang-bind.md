# `\![bind,カテゴリ名,パーツ名,数値]`

**カテゴリ:** surface 命令

穿上或脱下 dressup 部件。

- **类别名**: dressup 的类别。不可省略。
- **部件名**: 类别中的部件。留空时，该类别的所有部件均为操作对象。留空时也需要分隔符 `,`。
- **数值**: 1 表示穿上，0 表示脱下。留空或省略时，与菜单操作一样，反转当前状态（已穿上则脱下，已脱下则穿上）。

脚本执行后，先通知 SHIORI 事件 OnDressupChanged，然后通知 SHIORI 事件 OnNotifyDressupInfo。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![bind,head,ribbon,1]本体側の着せ替えとして設定された、headカテゴリのribbonを装着。\1\![bind,arm,,0]相方側の着せ替えとして設定された、armカテゴリのパーツを全て解除。
```
