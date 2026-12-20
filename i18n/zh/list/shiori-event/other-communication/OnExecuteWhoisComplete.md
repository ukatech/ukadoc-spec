# OnExecuteWhoisComplete

**カテゴリ:** 其他通信事件

通过 [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) 成功完成查询时触发。Reference 的排列与 OnExecuteHTTPComplete 相同，whois 中不存在的项为空。

- **Reference0**: `get`
- **Reference1**: 通过 --sync、--async 选项指定的字符串。
- **Reference2**: `whois://` 后接查询内容（去除前后的空白字符，不进行大小写等规范化）。例如域名为 `example.com` 时，结果为 `whois://example.com`。
- **Reference3**: 指定了 --nofile 选项时，为获取的数据内容。不过换行符会被替换为字节值 1。<br />
  否则为获取的文件的完整路径。
- **Reference4**: 获取结果代码。成功获取时为 200。失败时触发 [OnExecuteWhoisFailure](OnExecuteWhoisFailure.md)，其 Reference4 中包含失败原因。
- **Reference5**: 空。
- **Reference6**: 返回响应的服务器。每项采用 `Whois-Server: ホスト名` 的形式（端口不是 43 时为 `ホスト名:ポート`），按查询顺序排列，以字节值 1 代替换行符分隔。从 IANA 开始逐级查询时，首项为 `whois.iana.org`，末项为返回最终结果响应的服务器。指定 `--server=` 时，只有指定服务器一项。

通过 --async、--sync 指定以 On 开头的 ID 时，事件名为\[指定的 ID\]（失败时为\[指定的 ID\]Failure）。

**対応:** SSP 2.9.53
