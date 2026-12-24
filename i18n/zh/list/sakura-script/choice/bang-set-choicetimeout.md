# `\![set,choicetimeout,時間]`

**カテゴリ:** 选项命令

指定选项的超时时间，单位为毫秒。<br />
时间从对话全部显示完毕后开始计算。<br />
仅在该脚本中有效，即使写在选项之后也有效。<br />
选项超时时，会触发 [OnChoiceTimeout](../../shiori-event/choice/OnChoiceTimeout.md) 事件。

省略时间指定：恢复 SSP 本体的设置（设置的初始值为30秒）<br />
时间指定为0或-1：不超时

**対応:** Materia / SSP / CROW

## 記述例

```sakurascript
\q[早押し,FastPush]\![set,choicetimeout,500]
```
