# `\![set,choicetimeout,時間]`

**カテゴリ:** 選項指令

指定選項的逾時時間，單位為毫秒。<br />
時間會在對話全部顯示完畢後開始計算。<br />
僅在該腳本中有效，即使寫在選項之後也有效。<br />
選項逾時時，會觸發 [OnChoiceTimeout](../../shiori-event/choice/OnChoiceTimeout.md) 事件。

省略時間指定：恢復為 SSP 本體的設定（設定的初始值為 30 秒）<br />
時間指定為 0 或 -1：不會逾時

**対応:** Materia / SSP / CROW

## 記述例

```sakurascript
\q[早押し,FastPush]\![set,choicetimeout,500]
```
