# OnRecycleBinStatusUpdate

**カテゴリ:** OS state event

Occurs when files are placed in the Recycle Bin or the Recycle Bin is emptied in Explorer, and is sent to all running ghosts.<br />
It is also sent as *\[NOTIFY\]* when a ghost starts.

- **Reference0**: Number of files currently in the Recycle Bin
- **Reference1**: Size of the files currently in the Recycle Bin, in bytes
- **Reference2**: Change in the number of files currently in the Recycle Bin from the previous value
- **Reference3**: Change in the size of the files currently in the Recycle Bin from the previous value, in bytes
- **Reference4**: Always 1 (dummy for compatibility with OnRecycleBinEmpty)
- **Reference5**: Always empty (dummy for compatibility with OnRecycleBinEmpty)

The current count and size can also be read from [system.recyclebin.(key)](../../propertysystem/property-system/system.recyclebin.md) in the property system.

**対応:** SSP 2.6.04/Ref4 in 2.6.35
