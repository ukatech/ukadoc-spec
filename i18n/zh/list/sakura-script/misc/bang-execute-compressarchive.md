# `\![execute,compressarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** 未分类命令

将文件夹压缩为 ZIP 文件。文件扩展名为`.7z`时生成 7z 文件。建议使用完整路径。指定相对路径时，会将其解释为相对于 ghost/master/ 的路径。<br />
选项如下。

- **--event=事件标识符**: 指定事件标识符后，会在继续执行 Sakura Script 后续内容的同时进行压缩，完成后触发事件。如果标识符以 On 开头，则触发该标识符对应的事件；否则触发 OnCompressArchiveComplete 或 OnCompressArchiveFailure。省略时，脚本执行会暂停，直到处理完成。
- **--password=密码**: 使用指定密码启用 AES 加密 ZIP。省略时不加密。
- **--option=overwrite**: 如果压缩目标文件已存在，则删除后重新创建。`--option=overwrite`和`--option=append`均省略时，如果文件已存在，则不作任何更改并返回失败。
- **--option=append**: 如果压缩目标文件已存在，则向其中追加。如果其中存在同名文件，则用新文件替换（不区分大小写）。如果压缩目标不存在，则新建文件。可用于 ZIP 和 7z（文件扩展名为`.7z`时）。在 2.9.52 及更早版本中，向 ZIP 追加会导致无法提取原有内容，因此只能用于 7z。

有关操作完成后事件的规格，请参阅[OnCompressArchiveComplete](../../shiori-event/other/OnCompressArchiveComplete.md)和[OnCompressArchiveFailure](../../shiori-event/other/OnCompressArchiveFailure.md)。

目录名应指定为文件夹。\[SSP 2.9.33\] 如果不是文件夹（例如文件路径），则不进行压缩并返回失败（如果指定了`--event=`，失败事件（OnCompressArchiveFailure 或在标识符后附加`Failure`的事件）的`Reference1`为`invalid parameter`）。<br />
出于安全考虑，压缩目标被限制在 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其子目录中。<br />
此外，此限制可能会适时加强，因此最好将目标限定在存放 ghost 自身数据的文件夹及其子目录中。

**対応:** SSP 选项指定自 2.7.23 起支持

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
