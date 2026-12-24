# `\![execute,compressarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** Uncategorized commands

Compresses a folder into a ZIP file. If the file extension is `.7z`, the result is a 7z file. Full paths are recommended. Relative paths are interpreted relative to ghost/master/.<br />
The options are as follows.

- **--event=event identifier**: If an event identifier is specified, compression continues while the rest of the Sakura Script runs, and an event is raised when compression finishes. If the identifier starts with On, an event with that identifier is raised; otherwise, OnCompressArchiveComplete or OnCompressArchiveFailure is raised. If omitted, script execution stops until processing finishes.
- **--password=password**: Enables AES-encrypted ZIP using the specified password. If omitted, encryption is not used.
- **--option=overwrite**: If the destination file already exists, deletes and recreates it. If both `--option=overwrite` and `--option=append` are omitted, the operation fails without changing an existing file.
- **--option=append**: If the destination file already exists, adds to it. If it contains a file with the same name, replaces it with the new file (case-insensitive). If the destination does not exist, creates it. This option is available for ZIP and 7z (when the file extension is `.7z`). In 2.9.52 and earlier, use it only with 7z, because adding to a ZIP makes its original contents inaccessible.

For the events raised after processing, see [OnCompressArchiveComplete](../../shiori-event/other/OnCompressArchiveComplete.md) and [OnCompressArchiveFailure](../../shiori-event/other/OnCompressArchiveFailure.md).

Specify a folder as the directory name. \[SSP 2.9.33\] If it is not a folder (for example, a file path), the operation fails without compressing (if `--event=` is specified, `Reference1` of the failure event, either OnCompressArchiveFailure or the identifier with `Failure` appended, is `invalid parameter`).<br />
For security reasons, the compression destination is restricted to locations under folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders).<br />
This restriction may be tightened as needed, so it is safest to limit the destination to the folder containing the ghost's own data.

**対応:** SSP; options supported in 2.7.23 and later

## 記述例

```sakurascript
\![execute,compressarchive,backup.zip,savedata,--option=append]ghost/master/savedataフォルダの中身を、ghost/master/backup.zipに追加する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、Emily/Phase4.5のフォルダをtest.zipに圧縮してghostフォルダに置く。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnCompressComplete]非同期で圧縮を実行し、完了時にOnCompressCompleteイベントが発生する。
```
