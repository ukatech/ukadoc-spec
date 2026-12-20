# `\![execute,rdap-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分类命令

使用[※选项](bang-execute-http-options-URL.note.md)进行RDAP（Registration Data Access Protocol，RFC 9082・9083；whois的后继协议，通过HTTPS返回JSON）查询，并将响应的JSON保存到文件。指定`--nofile`时，可以不创建文件，通过事件接收内容。<br />
文件以`rdap_クエリ.json`为名称保存在\[执行命令的ghost的文件夹\]/ghost/master/var文件夹中（可用`--file=`更改）。每个查询使用不同的文件。

获取结果通过[OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md)通知，失败时通过[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)通知。<br />
`--sync`和`--async`的处理方式与`http-get`相同，若均未指定，脚本执行将暂停至处理结束。由于确定查询目标时可能需要先获取其他文件，建议指定`--async`。

- 查询……要查询的域名、IP地址或AS编号。写法与[`\![execute,whois-get,...]`](bang-execute-whois-get-query.md)相同（域名为`example.com`，IP地址为`192.0.2.1`、`192.0.2.0/24`、`2001:db8::1`，AS编号为`AS15169`）。格式不正确时不会进行查询，而是以[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4为`paramerror`报告失败。不支持RDAP的nameserver或entity查询。
- 查询目标……未指定`--server=`时，从IANA公开的RDAP bootstrap（RFC 9224，<https://data.iana.org/rdap/>中的`dns.json`、`ipv4.json`、`ipv6.json`、`asn.json`）中选择。域名选择末尾标签最长匹配的条目，IP地址选择前缀最长匹配的条目，AS编号选择范围匹配的条目；如果有https的URL，则使用该URL。SSP将bootstrap缓存1天，超过1天后会先检查是否有变更再使用（即使检查失败，只要有缓存也会使用）。对于bootstrap中未列出的TLD等，[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4会为`noserver`（有些ccTLD没有RDAP，只有whois，此时建议使用`whois-get`）。
- 实际获取的URL是在查询目标的基础URL后接上`domain/example.com`、`ip/192.0.2.1`或`autnum/15169`。会跟随重定向。Accept头优先使用`application/rdap+json`（可用`--accept=`更改）。

可用选项与`http-get`相同。此外，还可以进行以下指定。

- `--server=サーバー`……要查询的RDAP服务器。可以是`https://rdap.verisign.com/com/v1/`这样的基础URL，或主机名（`rdap.example.net`、`rdap.example.net:8443`；没有协议方案时使用https）。不使用bootstrap。
- `--sync=識別ID`、`--async=識別ID`、`--file=ファイル名`、`--nofile=文字コード`、`--nodescript`、`--timeout=秒数`、`--insecure`、`--header=`、`--accept=`、`--accept-language=`、`--no-cache`、`--info`、`--keep-error-body`、`--progress-notify`、`--ipv4`、`--ipv6`、`--http3`、`--log=`等……参见[※选项](bang-execute-http-options-URL.note.md)。`--streaming`会被忽略。`--insecure`、`--header=`、`--accept=`等仅对向查询目标发起的获取请求有效，不用于获取bootstrap。

对于不存在的域名等，RDAP服务器会返回404，因此[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4为`404`。要接收此时的JSON（错误内容），请指定`--keep-error-body`。<br />
响应内容不会被格式化。请由ghost解析JSON。

正在执行的请求可用[`\![cancel,rdap-get,クエリ]`](bang-cancel-rdap-query.md)取消。如果相同查询的请求已在进行，后发出的请求不会执行，Reference4为`downloading`。

!!! note "注"
    只能从ghost的脚本执行（不能从外部SSTP执行，与`http-get`相同）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,rdap-get,example.com,--async=OnRdapDone,--nofile]example.comのRDAPの応答(JSON)を、OnRdapDoneのReference3で受け取る。問い合わせ先は、IANAのbootstrapから選ばれる。
```

```sakurascript
\![execute,rdap-get,AS15169,--server=https://rdap.arin.net/registry/,--file=as15169.json,--async=OnRdapDone]ARINのRDAPサーバーにAS15169を問い合わせ、[実行したゴーストのフォルダ]/ghost/master/var/as15169.jsonに保存する。
```
