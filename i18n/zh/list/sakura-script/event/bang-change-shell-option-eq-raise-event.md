# `\![change,shell,シェル名(,--option=raise-event)]`

**カテゴリ:** 事件命令

切换到指定的 shell。<br />
如果指定的 shell 不存在，则忽略。<br />
更改后会通知 SHIORI 事件 [OnShellChanged](../../shiori-event/boot-close-change/OnShellChanged.md)。

将 shell 名称设为 lastinstalled 时，切换到最后安装的 shell。但如果 SSP 曾经退出，则无效。<br />
将 shell 名称设为 random 时，随机切换。

\[SSP 2.9.35\] 除 shell 名称外，也可指定 shell 的 [UUID](../../propertysystem/property-system/general-property/uuid.md)。

在 SSP 2.4.74 及更高版本中，如果在 shell 名称后指定 --option=raise-event，将与通过菜单执行切换操作一样，通知 [OnShellChanging](../../shiori-event/boot-close-change/OnShellChanging.md)。<br />
请注意，此时也可以通过 balloon break（通常为双击）中止操作。<br />
不指定时则不会通知。

**対応:** SSP / CROW / Ninix

## 記述例

```sakurascript
masterシェルに切り替え。\![change,shell,master]
```
