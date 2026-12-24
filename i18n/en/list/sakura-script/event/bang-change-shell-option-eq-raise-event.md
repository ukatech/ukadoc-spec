# `\![change,shell,シェル名(,--option=raise-event)]`

**カテゴリ:** Event command

Switches to the specified shell.<br />
The command is ignored if the shell does not exist.<br />
After the change, the SHIORI event [OnShellChanged](../../shiori-event/boot-close-change/OnShellChanged.md) is sent.

Set the shell name to lastinstalled to switch to the last installed shell. This is unavailable after SSP has been closed.<br />
Set the shell name to random to switch to a random shell.

\[SSP 2.9.35\] The shell's [UUID](../../propertysystem/property-system/general-property/uuid.md) can also be specified instead of its name.

In SSP 2.4.74 and later, adding --option=raise-event after the shell name sends [OnShellChanging](../../shiori-event/boot-close-change/OnShellChanging.md), just as when switching from the menu.<br />
In this case, the operation can also be canceled by a balloon break (usually a double-click).<br />
The event is not sent if the option is omitted.

**対応:** SSP / CROW / Ninix

## 記述例

```sakurascript
masterシェルに切り替え。\![change,shell,master]
```
