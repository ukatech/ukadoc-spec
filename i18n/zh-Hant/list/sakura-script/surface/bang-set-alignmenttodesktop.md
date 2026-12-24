# `\![set,alignmenttodesktop,方向]`

**カテゴリ:** surface 指令

將目前 scope 的 surface 吸附至桌面的指定方向。方向可指定為下列選項。

- **top**: 吸附於上方。
- **bottom**: 吸附於下方。
- **left**: 吸附於左方。
- **right**: 吸附於右方。
- **free**: 不吸附。
- **osuwari,選項,…**: \[SSP 2.9.33\] 追蹤其他視窗（前景視窗或指定視窗）或畫面的矩形（坐下）。選項以 `--名前=値` 的形式指定，包括 `--target=` `--origin=` `--target-origin=` `--x=` `--y=` `--interval=` `--xmove` `--ymove` `--noclip` `--area=` `--side=` `--margin=` `--zorder=`。所有選項都可省略。詳見[關於 `\![set,alignmenttodesktop,osuwari]`](bang-set-alignmenttodesktop.note.md)。
- **default**: 恢復 ghost 的預設設定（例如 descript.txt 的 [seriko.alignmenttodesktop](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md)）。

吸附於上方或下方時，無法沿垂直方向拖曳移動。<br />
吸附於左方或右方時，無法沿水平方向拖曳移動。

有效至 ghost 結束為止。

※上述指令寫成 alignment*on*desktop 也有效。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\1\![set,alignmenttodesktop,top]相方側がデスクトップ上部にくっつく。\![set,alignmenttodesktop,default]相方側の吸着が標準設定に戻る。
```

```sakurascript
\0\![set,alignmenttodesktop,osuwari,--target=active,--target-origin=center.top,--xmove,--area=workarea,--side=bottom]前面のウインドウの上端の中央に腰かける（横にだけ動かせる）。座れないときは、ワークエリアの下端に座る。\![set,alignmenttodesktop,default]
```
