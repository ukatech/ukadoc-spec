# currentghost.seriko.tooltip.scope(ID).textlist(当たり判定名).text

**カテゴリ:** 屬性系統

指定碰撞判定名稱的工具提示顯示字串。<br />
指定空字串並執行 SET 時，會刪除透過屬性新增的定義。若 surfaces.txt 中有相同碰撞判定名稱的定義，則恢復顯示該定義；否則不顯示工具提示。<br />
*\[SET 有效\]*

**対応:** SSP (2.3.83)

## 記述例

```
\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,頭をなでる]Head当たり判定で表示するツールチップを「頭をなでる」に変更\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,]空っぽの指定だと定義削除となり表示されなくなる
```
