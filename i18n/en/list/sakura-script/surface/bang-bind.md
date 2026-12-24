# `\![bind,カテゴリ名,パーツ名,数値]`

**カテゴリ:** Surface command

Puts on or removes dressup parts.

- **Category name**: The dressup category. Cannot be omitted.
- **Part name**: A part in the category. If left blank, all parts in the category are targeted. The separator `,` is required even when this is blank.
- **Value**: 1 puts the part on; 0 removes it. If blank or omitted, toggles the current state, as when using the menu (removes it if worn, or puts it on if not).

After the script runs, the SHIORI event OnDressupChanged is sent, followed by the SHIORI event OnNotifyDressupInfo.

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![bind,head,ribbon,1]本体側の着せ替えとして設定された、headカテゴリのribbonを装着。\1\![bind,arm,,0]相方側の着せ替えとして設定された、armカテゴリのパーツを全て解除。
```
