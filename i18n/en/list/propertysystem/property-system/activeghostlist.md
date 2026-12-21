# activeghostlist(ghost name/main character name/path).general property name

**カテゴリ:** Property system

**Type:** [Ghost information](type/ghost-info.md)

Gets information from a running ghost by its ghost name (name), main character name (sakuraname), or path.<br />
\[SSP 2.9.35\] A ghost can also be specified by its [UUID](general-property/uuid.md). The UUID is checked when there is no match for the ID, path, or name. If multiple ghosts with the same UUID are running, the first one in the list is used.

**対応:** SSP

## 記述例

```
activeghostlist(Emily/Phase4.5).name
activeghostlist(Emily/Phase4.5).username
```
