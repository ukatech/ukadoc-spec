# OnExecuteRDAPComplete

**カテゴリ:** 其他通信事件

[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)成功完成获取时发生。Reference的排列顺序与OnExecuteHTTPComplete相同。

- **Reference0**: `get`
- **Reference1**: 通过--sync或--async选项指定的字符串。
- **Reference2**: `rdap://`后接查询的内容（去除首尾空白）。例如域名`example.com`对应`rdap://example.com`。这不是实际获取的URL（实际URL可通过--info的`url_effective`获知）。
- **Reference3**: 指定--nofile选项时，为获取的JSON内容。但换行符会替换为字节值1。<br />
  否则为获取文件的完整路径。
- **Reference4**: 获取结果代码。成功获取时为200。失败时会触发[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)，其Reference4中包含失败原因或状态码。
- **Reference5**: Cookie字符串。
- **Reference6**: 收到的所有响应头。使用字节值1代替换行符分隔。

通过--async或--sync指定以On开头的ID时，事件名为\[指定的ID\]（失败时为\[指定的ID\]Failure）。

**対応:** SSP 2.9.53
