# activeghostlist(ghost名/本体侧名称/路径).通用属性名

**カテゴリ:** 属性系统

**类型:** [Ghost 信息](type/ghost-info.md)

根据运行中的ghost的名称（name）、本体侧名称（sakuraname）或路径获取信息。<br />
\[SSP 2.9.35\] 也可以通过ghost的[UUID](general-property/uuid.md)指定。当ID、路径和名称均不匹配时进行匹配。如果多个相同UUID的ghost正在运行，则使用列表中排在最前面的ghost。

**対応:** SSP

## 記述例

```
activeghostlist(Emily/Phase4.5).name
activeghostlist(Emily/Phase4.5).username
```
