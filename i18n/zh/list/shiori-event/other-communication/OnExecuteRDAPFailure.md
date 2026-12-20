# OnExecuteRDAPFailure

**カテゴリ:** 其他通信事件

[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)获取出错时发生。Reference与Complete相同。但除了[与OnExecuteHTTPFailure相同](OnExecuteHTTPFailure.md)的差异（Reference3、Reference4、Reference6；仅在指定`--keep-error-body`时包含错误响应的正文）外，还有以下不同点。

- **Reference4**: 失败原因或HTTP状态码（如404）。对于不存在的域名等，RDAP服务器会返回404。失败原因与[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)相同，并增加以下原因。另请参阅[\[失败原因\]](../network-update/caption_updateresultfailure.md)。
  - `paramerror`……查询格式不正确，或`--server=`的指定不正确。未发出查询。
  - `noserver`……IANA的bootstrap未列出接受该查询的RDAP服务器（仅在未指定`--server=`时）。
  - `parse`……已获取bootstrap，但无法读取。
  - `downloading`……对同一查询的请求已在进行中。

**対応:** SSP 2.9.53
