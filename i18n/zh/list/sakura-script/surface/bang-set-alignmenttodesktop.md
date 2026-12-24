# `\![set,alignmenttodesktop,方向]`

**カテゴリ:** surface 命令

将当前 scope 的 surface 吸附到桌面的指定方向。方向可指定为以下值。

- **top**: 吸附到上方。
- **bottom**: 吸附到下方。
- **left**: 吸附到左侧。
- **right**: 吸附到右侧。
- **free**: 不吸附。
- **osuwari,选项,…**: \[SSP 2.9.33\] 跟随其他窗口（前台窗口或指定窗口）或屏幕的矩形区域（坐下）。选项采用 `--名前=値` 的形式，包括 `--target=` `--origin=` `--target-origin=` `--x=` `--y=` `--interval=` `--xmove` `--ymove` `--noclip` `--area=` `--side=` `--margin=` `--zorder=`。所有选项均可省略。详见[关于 `\![set,alignmenttodesktop,osuwari]`](bang-set-alignmenttodesktop.note.md)。
- **default**: 恢复 ghost 的默认设置（如 descript.txt 中的 [seriko.alignmenttodesktop](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md)）。

吸附到上方或下方时，无法沿上下方向拖动。<br />
吸附到左侧或右侧时，无法沿左右方向拖动。

在 ghost 退出前有效。

※上述命令写成 alignment*on*desktop 也有效。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\1\![set,alignmenttodesktop,top]相方側がデスクトップ上部にくっつく。\![set,alignmenttodesktop,default]相方側の吸着が標準設定に戻る。
```

```sakurascript
\0\![set,alignmenttodesktop,osuwari,--target=active,--target-origin=center.top,--xmove,--area=workarea,--side=bottom]前面のウインドウの上端の中央に腰かける（横にだけ動かせる）。座れないときは、ワークエリアの下端に座る。\![set,alignmenttodesktop,default]
```
