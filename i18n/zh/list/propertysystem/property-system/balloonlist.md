# balloonlist(balloon名/路径).通用属性名

**カテゴリ:** 属性系统

**类型:** [Balloon 信息](type/balloon-info.md)

根据balloon的名称或路径获取信息。<br />
\[SSP 2.9.35\] 也可以通过balloon的[UUID](general-property/uuid.md)指定。当ID、路径和名称均不匹配时进行匹配。如果存在多个相同UUID的balloon，则使用列表中排在最前面的balloon。

**対応:** SSP

## 記述例

```
balloonlist(バルーン名).path
```
