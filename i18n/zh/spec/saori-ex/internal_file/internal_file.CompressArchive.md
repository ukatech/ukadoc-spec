# CompressArchive

**カテゴリ:** internal_file

将文件夹压缩为 ZIP 文件（或 7z 文件）。这是通过 SAORI over DirectSSTP 调用与[SSTP 的 EXECUTE](../../sstp/method_execute.md)的`CompressArchive`相同的处理。<br />
归档格式由压缩目标的扩展名决定。`.7z`为 7z（使用 LZMA 进行固实压缩），其他均为 ZIP（即使指定`.lzh`或`.cab`，内容仍为 ZIP）。<br />
归档处理可能需要数秒，因此强烈建议使用[`--async`](../async.md)。同步调用时，ghost 会在处理期间停止响应。

- **Argument1**: 压缩目标归档文件的路径。相对路径以 ghost 文件夹（ghost/master）为基准。分隔符可以使用`/`或`\`。在没有 ghost 的调用中传入相对路径时返回 400（`ghost required`）。
- **Argument2**: 要压缩的文件夹的路径（递归包含其中的文件，但不包含隐藏文件和隐藏文件夹及其内容）。写法与 Argument1 相同。不存在时返回 400（`file not found`）。此路径不限于 SSP 管理的文件夹，也可以压缩管理范围之外的文件夹（只有压缩目标受限制）。\[SSP 2.9.33\] 传入的不是文件夹（例如文件路径）时返回 400（`invalid parameter`）。在此之前，传入文件路径时会返回 500（`file not found`）并失败。

选项如下（同名选项写入两次时，后者生效）。

- --password=密码……使用指定密码加密（ZIP 则为 AES 加密 ZIP）。
- --option=选项……将以下值以逗号分隔**合并为一个**选项指定（例如`--option=overwrite,lzma`。如果分成两个`--option=`，则只有后者生效）。<br />
  overwrite……如果压缩目标归档文件已存在，则替换它。<br />
  append……如果压缩目标归档文件已存在，则向其中追加。如果其中存在同名文件，则用新文件替换（不区分大小写）。在 \[SSP 2.9.52\] 及更早版本中，向 ZIP 追加会导致无法提取原有内容，因此只能用于 7z。<br />
  lzma……使用 LZMA 压缩（用于 ZIP；7z 始终使用 LZMA，因此指定此选项不会改变结果）。<br />
  headerencrypt……也加密文件头（文件名列表）（需要`--password=`）。**仅对 7z 有效，对 ZIP 不起作用**（ZIP 中的文件名仍未加密）。<br />
  如果压缩目标归档文件已存在，且未指定`overwrite`或`append`，则返回 400（`file exists`）。

成功时返回 200，`Result`包含压缩的文件数，`Value0`包含压缩后的字节数，`Value1`包含压缩前（解压后）的字节数（均为十进制整数）。这些值与 SSTP 的 EXECUTE 的[OnCompressArchiveComplete](../../../list/shiori-event/other/OnCompressArchiveComplete.md)的`Reference1`～`Reference3`相同；使用[`--async`](../async.md)时，分别放入`Reference1`（`Result`）以及`Reference4`和`Reference5`（`Value0`和`Value1`）。<br />
ZIP 的`Value0`是归档文件增加的字节数（包括文件头和中央目录；使用`append`时仅计算追加部分），比压缩数据本身的大小略大。<br />
\[SSP 2.9.26\] ZIP 也会正确返回文件数和字节数（在 \[SSP 2.9.25\] 中，压缩为 ZIP 时这些值为 0）。

失败情况如下。400 包括`file not found`（压缩源不存在）/ `invalid parameter`（参数不足、路径为空、选项无效、\[SSP 2.9.33\] 压缩源不是文件夹）/ `ghost required` / `file exists` / `path not allowed`（压缩目标在 SSP 管理的文件夹之外）。500 表示`open failed`等压缩失败的原因。

出于安全考虑，压缩目标被限制在 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其子目录中。检查路径时会先解析`..`等内容。此外，此限制可能会适时加强，因此最好将目标限定在存放 ghost 自身数据的文件夹及其子目录中。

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
