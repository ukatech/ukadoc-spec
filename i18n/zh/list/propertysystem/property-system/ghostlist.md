# ghostlist(ghost名/本体侧名称/路径).通用属性名

**カテゴリ:** 属性系统

**类型:** [Ghost 信息](type/ghost-info.md)

通过该 ghost 的 ghost 名（name）、本体侧名称（sakuraname）或路径获取信息。<br />
\[SSP 2.9.35\] 也可以通过 ghost 的 [UUID](general-property/uuid.md) 指定（`ghostlist(R5dVNluBvKjtQqjP0dAuoA==).name`）。当 ID、路径和名称均不匹配时进行 UUID 匹配。如果有多个 ghost 的 UUID 相同，则使用排列在最前面的一个。

**対応:** SSP / CROW

## 記述例

```
ghostlist(Emily/Phase4.5).sakuraname
ghostlist(Emily/Phase4.5).craftmanw
```
