# `\![open,sliderinput,ID,表示時間,現在値,最小,最大,オプション]`

**カテゴリ:** 開啟指令

開啟以滑桿調整數值的 InputBox。<br />
省略時，目前值為 0、最小值為 0、最大值為 100。若目前值超出範圍，則會設為最小值或最大值。<br />
確定輸入時會觸發 SHIORI 事件 [OnUserInput](../../shiori-event/inputbox/OnUserInput.md)，Reference1 中會放入輸入值。<br />
可使用 --option=○○ 的形式指定[※選項](bang-close-textareabox-ID.note.md)。<br />
其他行為與 [inputbox](bang-open-inputbox-ID.md) 相同。<br />
允許的最小值為 -2147483648，最大值為 2147483647。

**対応:** SSP

## 記述例

```sakurascript
\![open,sliderinput,スライダーテスト,30000,50,0,100]初期値が50、最小値が0、最大が100のスライダー型InputBoxを開く。30秒でタイムアウトする。
```

```sakurascript
\![open,sliderinput,スライダーテスト,--timeout=30000,"--text=50,0,100"] 上記と同じ(新オプション指定)
```
