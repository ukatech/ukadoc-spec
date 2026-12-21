# balloonlist(balloon name/path).general property name

**カテゴリ:** Property system

**Type:** [Balloon information](type/balloon-info.md)

Gets information from a balloon by its name or path.<br />
\[SSP 2.9.35\] A balloon can also be specified by its [UUID](general-property/uuid.md). The UUID is checked when there is no match for the ID, path, or name. If multiple balloons have the same UUID, the first one in the list is used.

**対応:** SSP

## 記述例

```
balloonlist(バルーン名).path
```
