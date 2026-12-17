# system.recyclebin.(key)

**カテゴリ:** Property system

Recycle Bin status. The strings that can be used for (key) are as follows.

- **count**: Number of files currently in the Recycle Bin, as a decimal integer.
- **size**: Size of the files currently in the Recycle Bin, in bytes, as a decimal integer.

Returns the latest value cached by SSP rather than checking the Recycle Bin on every read. The cached Recycle Bin contents are updated when SSP receives a change notification, so they may briefly differ from the actual state until the notification arrives.<br />
The values are the same as Reference0 and Reference1 of [OnRecycleBinStatusUpdate](../../shiori-event/os-state/OnRecycleBinStatusUpdate.md).

**対応:** SSP
