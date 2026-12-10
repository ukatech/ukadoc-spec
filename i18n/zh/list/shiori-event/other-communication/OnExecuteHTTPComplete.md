# OnExecuteHTTPComplete

**カテゴリ:** 其他通信事件

execute-http成功获取数据时触发。

- **Reference0**: post/get/head/put/delete/patch/options 之一
- **Reference1**: 通过--sync或--async选项指定的字符串。
- **Reference2**: 目标URL。
- **Reference3**: 指定--nofile选项时，为获取的数据内容。但换行符会被替换为字节值1。<br />
  否则为获取的文件的完整路径。
- **Reference4**: 获取结果代码。成功时为200。失败时会触发[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)，其Reference4中包含失败原因或状态码。另请参阅[\[失败原因\]](../network-update/caption_updateresultfailure.md)。
- **Reference5**: Cookie字符串。
- **Reference6**: 收到的所有响应头。以字节值1代替换行符分隔。 \[2.6.40\]

**対応:** SSP / Ninix
