# `\![execute,extractarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** Uncategorized command

Extracts a ZIP file. Full paths are recommended. Relative paths are interpreted relative to ghost/master/.<br />
The options are as follows.

- **--event=event identifier**: If an event identifier is specified, extraction continues while the rest of the Sakura Script executes, and an event is raised when extraction is complete. If the identifier begins with On, the event with that identifier is raised; otherwise, OnExtractArchiveComplete or OnExtractArchiveFailure is raised. If omitted, script execution stops until processing is complete.
- **--password=password**: Extracts using the specified password without prompting for one. If omitted, no password is used, and extraction fails for ZIP files that require one.

For details of the events raised after processing, see [OnExtractArchiveComplete](../../shiori-event/other/OnExtractArchiveComplete.md) and [OnExtractArchiveFailure](../../shiori-event/other/OnExtractArchiveFailure.md).<br />
For security reasons, extraction is restricted to folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders) and their subfolders.<br />
This restriction may be tightened as needed, so it is safest to restrict extraction to the folder containing the ghost's own data and its subfolders.

**対応:** SSP; options supported since 2.7.23

## 記述例

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、test.zipをemily4フォルダに解凍する。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnExtractComplete]非同期で解凍を実行し、完了時にOnExtractCompleteイベントが発生する。
```
