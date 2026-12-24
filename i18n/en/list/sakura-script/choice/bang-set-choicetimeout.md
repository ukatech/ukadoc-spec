# `\![set,choicetimeout,時間]`

**カテゴリ:** Choice command

Sets the choice timeout in milliseconds.<br />
The timer starts after the talk has finished displaying.<br />
This applies only within the current script, even if written after the choices.<br />
When a choice times out, the [OnChoiceTimeout](../../shiori-event/choice/OnChoiceTimeout.md) event occurs.

If the time is omitted: Restores the SSP setting (30 seconds by default).<br />
If the time is 0 or -1: No timeout.

**対応:** Materia / SSP / CROW

## 記述例

```sakurascript
\q[早押し,FastPush]\![set,choicetimeout,500]
```
