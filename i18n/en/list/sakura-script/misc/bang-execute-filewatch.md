# `\![execute,filewatch,パス,オプション...]`

**カテゴリ:** Uncategorized command

Starts monitoring the specified file or directory and sends an [OnExecuteFileWatchChange](../../shiori-event/other-communication/OnExecuteFileWatchChange.md) notification whenever it changes. If monitoring cannot start, or if the monitored directory disappears during monitoring, an [OnExecuteFileWatchFailure](../../shiori-event/other-communication/OnExecuteFileWatchFailure.md) notification is sent and monitoring ends. This command cannot be executed in scripts sent externally, such as through SSTP.<br />
The parameters are as follows.

- **Path**: The file or directory to monitor. Relative paths are interpreted relative to ghost/master/.
- **--async=event or identifier**: If a string beginning with On is specified, that event is raised instead of the events described below. If omitted, the events described below are raised and the identifier is empty.
- **--debounce=milliseconds**: Waits this long after change notifications stop, and sends a notification if no further changes occur during that time. It continues waiting while changes occur, combining successive changes during a write into one notification. However, a notification is sent three times the specified interval after the first change, even if changes continue. Defaults to 500. Set to 0 to notify without waiting.

When a file is specified, updates, creation, and deletion are reported. A file that does not yet exist can also be specified, and its creation is reported. However, the directory containing the file must exist.<br />
When a directory is specified, only the creation, deletion, renaming, and updating of files or directories directly within it are reported. The notification does not identify which file changed, and changes inside subdirectories are not reported. To monitor a directory as such, it must exist when the command is executed (a nonexistent path is monitored as a file).<br />
Specifying the same path again replaces the previous specification. All monitoring stops when the ghost exits.

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,filewatch,config.json,--async=OnConfigChanged]ghost/master/config.jsonが変化するたびに、OnConfigChangedイベントが起きる。
```
