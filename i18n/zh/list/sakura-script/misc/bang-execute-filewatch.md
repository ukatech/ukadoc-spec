# `\![execute,filewatch,パス,オプション...]`

**カテゴリ:** 未分类命令

开始监视指定文件或目录，每次发生变化时通过 [OnExecuteFileWatchChange](../../shiori-event/other-communication/OnExecuteFileWatchChange.md) 通知。如果无法开始监视，或监视期间目标目录消失，则通过 [OnExecuteFileWatchFailure](../../shiori-event/other-communication/OnExecuteFileWatchFailure.md) 通知，并结束该监视。无法在通过 SSTP 等从外部发送的脚本中执行。<br />
参数如下。

- **路径**：要监视的文件或目录。指定相对路径时，将其解释为相对于 ghost/master/ 的路径。
- **--async=事件或标识符**：指定以 On 开头的字符串时，将触发该事件，而非下述事件。省略时触发下述事件，标识符为空。
- **--debounce=毫秒**：变化通知停止后等待指定时间，若期间没有新的变化则发出通知。变化持续时会继续等待，因此写入过程中连续发生的变化会合并为一次通知。但即使变化未停止，从首次变化起经过指定时间的3倍后也会发出通知。省略时为500。指定为0时立即通知。

指定文件时，通知文件的更新、创建和删除。也可以指定尚不存在的文件，文件创建时会发出通知。但存放该文件的目录必须已存在。<br />
指定目录时，仅通知其直属文件或目录的创建、删除、重命名和更新，不通知具体哪个文件发生了变化，也不通知子目录中的变化。要将目录作为监视目标，该目录必须在执行时存在（不存在的路径会作为文件监视）。<br />
再次指定相同路径时，将替换之前的设置。ghost 退出时会解除所有监视。

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,filewatch,config.json,--async=OnConfigChanged]ghost/master/config.jsonが変化するたびに、OnConfigChangedイベントが起きる。
```
