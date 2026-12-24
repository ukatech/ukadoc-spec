# CompressArchive

**カテゴリ:** internal_file

Compresses a folder into a ZIP file (or 7z file). This makes the same operation as [SSTP EXECUTE](../../sstp/method_execute.md) `CompressArchive` callable from SAORI over DirectSSTP.<br />
The archive format is determined by the destination extension. `.7z` produces a 7z archive (compressed as a solid archive with LZMA); all other extensions produce ZIP archives (even if `.lzh` or `.cab` is specified, the contents are ZIP).<br />
Archive processing can take several seconds, so [`--async`](../async.md) is strongly recommended. If called synchronously, the ghost stops while processing is in progress.

- **Argument1**: Path to the destination archive. Relative paths are relative to the ghost's folder (ghost/master). Either `/` or `\` can be used as a separator. Passing a relative path in a call without a ghost returns 400 (`ghost required`).
- **Argument2**: Path to the folder to compress (files inside it are included recursively, except hidden files and hidden folders, including their contents). The path format is the same as for Argument1. If it does not exist, returns 400 (`file not found`). This path is not limited to folders managed by SSP; folders outside its control can also be compressed (only the destination is restricted). \[SSP 2.9.33\] Passing something other than a folder (such as a file path) returns 400 (`invalid parameter`). Previously, passing a file path failed with 500 (`file not found`).

The options are as follows (if the same name is specified twice, the later one takes effect).

- --password=password: Encrypts using the specified password (AES-encrypted ZIP for ZIP archives).
- --option=options: Specify the following values as a **single**, comma-separated option (as in `--option=overwrite,lzma`; if `--option=` is specified twice, only the later one takes effect).<br />
  overwrite: Replaces the destination archive if it already exists.<br />
  append: Adds to the destination archive if it already exists. If it contains a file with the same name, replaces it with the new file (case-insensitive). In \[SSP 2.9.52\] and earlier, use this only with 7z, because adding to a ZIP makes its original contents inaccessible.<br />
  lzma: Compresses with LZMA (for ZIP; 7z always uses LZMA, so specifying this has no effect).<br />
  headerencrypt: Also encrypts the header (the list of file names); requires `--password=`. **Works only with 7z and has no effect on ZIP** (file names remain unencrypted in ZIP).<br />
  If the destination archive already exists and neither `overwrite` nor `append` is specified, returns 400 (`file exists`).

On success, returns 200 with the number of compressed files in `Result`, the compressed size in bytes in `Value0`, and the uncompressed size in bytes in `Value1` (decimal integers). These are the same values as `Reference1` through `Reference3` of [OnCompressArchiveComplete](../../../list/shiori-event/other/OnCompressArchiveComplete.md) for SSTP EXECUTE. With [`--async`](../async.md), they are placed in `Reference1` (`Result`) and `Reference4` and `Reference5` (`Value0` and `Value1`).<br />
For ZIP, `Value0` is the number of bytes added to the archive (including headers and the central directory; only the added portion for `append`), so it is slightly larger than the compressed data alone.<br />
\[SSP 2.9.26\] The file count and byte counts are also set correctly for ZIP (\[SSP 2.9.25\] returns 0 for ZIP compression).

Failures are as follows. A 400 response indicates `file not found` (the source does not exist) / `invalid parameter` (missing arguments, empty path, invalid option, or, in \[SSP 2.9.33\], the source is not a folder) / `ghost required` / `file exists` / `path not allowed` (the destination is outside folders managed by SSP). A 500 response gives the reason compression failed, such as `open failed`.

For security reasons, the compression destination is restricted to locations under folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders). Paths are checked after resolving `..` and similar components. This restriction may be tightened as needed, so it is safest to limit the destination to the folder containing the ghost's own data.

## 記述例

```
Argument0: CompressArchive
Argument1: save/backup.zip
Argument2: save/data
Argument3: --option=overwrite
Argument4: --async=OnBackupDone

→ 204（結果はOnBackupDoneイベントで届く）
```

**対応:** SSP 2.9.25
