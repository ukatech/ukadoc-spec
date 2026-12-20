# OnExecuteWhoisFailure

**カテゴリ:** 其他通信事件

通过 [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) 查询失败时触发。Reference 与 Complete 相同，但以下各项不同。

- **Reference3**: 指定了 --nofile 选项时为空，否则为保存目标文件的完整路径（不会创建文件）。
- **Reference4**: 失败原因。为以下值之一。另请参阅 [\[失败原因\]](../network-update/caption_updateresultfailure.md)。
  - `paramerror`……查询内容的格式不正确，或 `--server=` 的指定不正确。未发起查询。
  - `timeout`……无法连接或已超时（无响应）。
  - `artificial`……因 [`\![cancel,whois-get,クエリ]`](../../sakura-script/misc/bang-cancel-whois-query.md) 等而中断。
  - `downloading`……相同查询已在进行中（后发起的查询会失败）。
  - `readonly`、`fileio`……无法打开或写入保存目标文件。
  - `error`……上述情况以外的失败。
- **Reference6**: 空。

从 IANA 开始逐级查询时，如果只有对第二个及之后的服务器的查询失败，则不视为失败，而是通过 [OnExecuteWhoisComplete](OnExecuteWhoisComplete.md) 通知前一个服务器的响应。

**対応:** SSP 2.9.53
