# `\![execute,extractarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** 未分类命令

解压 ZIP 文件。建议使用完整路径指定。指定相对路径时，将其解释为相对于 ghost/master/ 的路径。<br />
选项如下。

- **--event=事件标识符**：指定事件标识符后，解压将与后续 Sakura Script 的执行同时进行，完成后触发事件。如果标识符以 On 开头，则触发该标识符对应的事件，否则触发 OnExtractArchiveComplete 或 OnExtractArchiveFailure。省略时，脚本将暂停执行，直到处理完成。
- **--password=密码**：使用指定密码解压，不再询问密码。省略时按无密码处理，对于需要密码的 ZIP 文件会解压失败。

有关操作完成后触发的事件的规范，请参阅 [OnExtractArchiveComplete](../../shiori-event/other/OnExtractArchiveComplete.md) 和 [OnExtractArchiveFailure](../../shiori-event/other/OnExtractArchiveFailure.md)。<br />
出于安全考虑，解压目标仅限于 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其下级目录。<br />
此外，由于此限制可能会适时加强，最好将解压目标限定在存放 ghost 自身数据的文件夹及其下级目录中。

**対応:** SSP 选项指定从2.7.23开始支持

## 記述例

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、test.zipをemily4フォルダに解凍する。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnExtractComplete]非同期で解凍を実行し、完了時にOnExtractCompleteイベントが発生する。
```
