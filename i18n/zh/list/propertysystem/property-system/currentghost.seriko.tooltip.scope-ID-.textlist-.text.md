# currentghost.seriko.tooltip.scope(ID).textlist(当たり判定名).text

**カテゴリ:** 属性系统

指定命中判定名称的工具提示显示文本。<br />
使用空字符串执行 SET 时，会删除通过属性添加的定义。如果 surfaces.txt 中存在相同命中判定名称的定义，则恢复显示该定义的内容；否则不显示工具提示。<br />
*\[SET 有效\]*

**対応:** SSP (2.3.83)

## 記述例

```
\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,頭をなでる]Head当たり判定で表示するツールチップを「頭をなでる」に変更\![set,property,currentghost.seriko.tooltip.scope(0).textlist(Head).text,]空っぽの指定だと定義削除となり表示されなくなる
```
