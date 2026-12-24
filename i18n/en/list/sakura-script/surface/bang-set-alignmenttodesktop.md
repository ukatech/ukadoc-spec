# `\![set,alignmenttodesktop,方向]`

**カテゴリ:** Surface command

Attaches the current scope's surface to the desktop in the specified direction. The following directions can be specified.

- **top**: Attach to the top.
- **bottom**: Attach to the bottom.
- **left**: Attach to the left.
- **right**: Attach to the right.
- **free**: No attachment.
- **osuwari,option,…**: \[SSP 2.9.33\] Follow another window (the foreground window or a specified window) or a screen rectangle (osuwari). Options take the form `--名前=値` and include `--target=` `--origin=` `--target-origin=` `--x=` `--y=` `--interval=` `--xmove` `--ymove` `--noclip` `--area=` `--side=` `--margin=` `--zorder=`. All are optional. For details, see [About `\![set,alignmenttodesktop,osuwari]`](bang-set-alignmenttodesktop.note.md).
- **default**: Restore the ghost's default setting (such as [seriko.alignmenttodesktop](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md) in descript.txt).

When attached to the top or bottom, the surface cannot be dragged vertically.<br />
When attached to the left or right, the surface cannot be dragged horizontally.

Remains effective until the ghost exits.

Note: The above also works when written as alignment*on*desktop.

**対応:** SSP / Ninix

## 記述例

```sakurascript
\1\![set,alignmenttodesktop,top]相方側がデスクトップ上部にくっつく。\![set,alignmenttodesktop,default]相方側の吸着が標準設定に戻る。
```

```sakurascript
\0\![set,alignmenttodesktop,osuwari,--target=active,--target-origin=center.top,--xmove,--area=workarea,--side=bottom]前面のウインドウの上端の中央に腰かける（横にだけ動かせる）。座れないときは、ワークエリアの下端に座る。\![set,alignmenttodesktop,default]
```
