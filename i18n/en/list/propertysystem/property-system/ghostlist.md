# ghostlist(ghost name/sakura name/path).general property name

**カテゴリ:** Property system

**Type:** [Ghost information](type/ghost-info.md)

Retrieves information using the ghost's name (name), sakura name (sakuraname), or path.<br />
\[SSP 2.9.35\] The ghost can also be specified by [UUID](general-property/uuid.md) (`ghostlist(R5dVNluBvKjtQqjP0dAuoA==).name`). The UUID is checked if there is no match for the ID, path, or name. If multiple ghosts have the same UUID, the first one in the list is selected.

**対応:** SSP / CROW

## 記述例

```
ghostlist(Emily/Phase4.5).sakuraname
ghostlist(Emily/Phase4.5).craftmanw
```
