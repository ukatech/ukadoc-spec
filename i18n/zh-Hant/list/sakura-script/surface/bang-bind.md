# `\![bind,カテゴリ名,パーツ名,数値]`

**カテゴリ:** surface 指令

穿上或脫下 dressup 部件。

- **類別名稱**: dressup 的類別。不可省略。
- **部件名稱**: 類別中的部件。留空時，對類別中的所有部件生效。留空時仍需保留分隔用的 `,`。
- **數值**: 1 為穿上，0 為脫下。留空或省略時，如同操作選單一樣反轉目前狀態（已穿上則脫下，已脫下則穿上）。

指令碼執行後，會通知 SHIORI 事件 OnDressupChanged，接著通知 SHIORI 事件 OnNotifyDressupInfo。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![bind,head,ribbon,1]本体側の着せ替えとして設定された、headカテゴリのribbonを装着。\1\![bind,arm,,0]相方側の着せ替えとして設定された、armカテゴリのパーツを全て解除。
```
