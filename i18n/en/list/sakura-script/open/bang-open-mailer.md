# `\![open,mailer,パラメータ]`

**カテゴリ:** Open command

Creates an email addressed to the recipient specified in the parameter using the mailer configured in the baseware. If omitted, launches the mailer without specifying a recipient.<br />
The mailer is specified under "External applications -\> Mailer settings" in the baseware settings of the owner draw menu.

**対応:** Materia / SSP

## 記述例

```sakurascript
\![open,mailer,test@example.com]送信先アドレスにtest@example.comが入ったメーラーを開く。
```
