# `\![set,balloontimeout,時間]`

**カテゴリ:** Balloon, text command

Sets the balloon display timeout in milliseconds.<br />
The timeout is counted from when the script finishes displaying. A value of 0 or less disables the timeout.<br />
Valid only within the current script.

Time omitted: Restores the SSP setting (the initial default is 15 seconds).<br />
Time set to 0 or -1: No timeout.

**対応:** SSP

## 記述例

```sakurascript
\![set,balloontimeout,3000]このトークは、喋り終わってから3秒でバルーンが閉じる。
```
