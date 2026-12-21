# currentghost.seriko.tooltip.scope(ID).textlist(当たり判定名).text

**カテゴリ:** Property system

The tooltip text displayed for the specified collision region name.<br />
SET with an empty string removes the definition added through the property. If surfaces.txt has a definition with the same collision region name, its tooltip is displayed again; otherwise, no tooltip is displayed.<br />
*\[SET supported\]*

**対応:** SSP (2.3.83)

## 記述例

```
\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,頭をなでる]Head当たり判定で表示するツールチップを「頭をなでる」に変更\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,]空っぽの指定だと定義削除となり表示されなくなる
```
