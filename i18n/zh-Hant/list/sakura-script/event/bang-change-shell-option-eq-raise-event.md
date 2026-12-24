# `\![change,shell,シェル名(,--option=raise-event)]`

**カテゴリ:** 事件指令

切換至指定的 shell。<br />
若沒有相應的 shell，則忽略此指令。<br />
變更後會通知 SHIORI 事件 [OnShellChanged](../../shiori-event/boot-close-change/OnShellChanged.md)。

將 shell 名稱設為 lastinstalled，可切換至最後安裝的 shell。但若 SSP 曾經結束，則無效。<br />
將 shell 名稱設為 random，可隨機切換。

\[SSP 2.9.35\] 除了 shell 名稱，也可指定 shell 的 [UUID](../../propertysystem/property-system/general-property/uuid.md)。

在 SSP 2.4.74 以後的版本中，於 shell 名稱後加上 --option=raise-event，便會如同從選單執行切換操作時一樣通知 [OnShellChanging](../../shiori-event/boot-close-change/OnShellChanging.md)。<br />
請注意，此時也可透過 balloon break（通常為按兩下）中止操作。<br />
若未指定，則不會通知。

**対応:** SSP / CROW / Ninix

## 記述例

```sakurascript
masterシェルに切り替え。\![change,shell,master]
```
