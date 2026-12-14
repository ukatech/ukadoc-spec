# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分类命令

指定主机名时查询IP，指定IP时查询主机名。支持IPv6。<br />
参数如下。

- --host=主机名或IP
- --event=事件或标识符……指定以On开头的字符串时，将触发该事件（而不是下述事件）
- --type=记录类型 \[2.9.48\]……查询DNS，查找指定类型的记录。可指定`A`、`AAAA`、`NS`、`CNAME`、`SOA`、`PTR`、`MX`、`TXT`、`SRV`、`SVCB`、`HTTPS`、`CAA`，不区分大小写。也可以使用编号（如`65`或`TYPE65`）。其他类型（如`TLSA`或`DNSKEY`）会失败。省略时，指定IP则使用`PTR`（反向解析），指定主机名则使用`A`。
- --server=DNS服务器 \[2.9.48\]……要查询的DNS服务器。须为IPv4地址或主机名，不能指定IPv6服务器。省略时查询Windows中设置的服务器。
- --tcp \[2.9.48\]……仅使用TCP查询。无值。
- --norecurse \[2.9.48\]……不请求递归查询。无值。结果因服务器而异。

仅在指定了--type、--server、--tcp、--norecurse中的任意一个时，才直接查询DNS。如果都未指定，则与以往一样，通过Windows名称解析（也会使用hosts文件等）只查询一个IP或主机名。<br />
直接查询DNS时，会通知所有找到的记录。格式与dig命令相近，但名称末尾不带点（例如：MX为`10 mx.example.com`，CAA为`0 issue "example.net"`，HTTPS为`1 . alpn="h3,h2"`）。查询无响应的服务器时，约需10秒才会通知失败。

有关执行期间及执行后的事件规格，请参阅[OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md)和[OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
