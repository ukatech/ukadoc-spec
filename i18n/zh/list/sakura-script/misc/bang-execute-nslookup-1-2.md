# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分类命令

指定主机名时查询 IP，指定 IP 时查询主机名。支持 IPv6。<br />
参数如下。

- **--host=主机名或 IP**: 查询目标。不可省略。
- **--event=事件或标识符**: 指定以 On 开头的字符串时，触发该事件（而非下述事件）。省略时触发下述事件，标识符为空。
- **--type=记录类型 \[2.9.48\]**: 查询 DNS，查找指定类型的记录。可指定`A`、`AAAA`、`NS`、`CNAME`、`SOA`、`PTR`、`MX`、`TXT`、`SRV`、`SVCB`、`HTTPS`、`CAA`，不区分大小写。也可以使用编号（如`65`或`TYPE65`）。其他类型（如`TLSA`或`DNSKEY`）会失败。省略时，指定 IP 则为`PTR`（反向查询），指定主机名则为`A`。
- **--server=DNS 服务器 \[2.9.48\]**: 要查询的 DNS 服务器。使用 IPv4 地址或主机名，不能指定 IPv6 服务器。省略时查询 Windows 中配置的服务器。
- **--tcp \[2.9.48\]**: 仅通过 TCP 查询。无值。
- **--norecurse \[2.9.48\]**: 不请求递归查询。无值。结果因服务器而异。

仅在指定 --type、--server、--tcp、--norecurse 中任意一项时直接查询 DNS。如果均未指定，则与以往一样通过 Windows 名称解析（也使用 hosts 文件等）只查询一个 IP 或主机名。<br />
直接查询 DNS 时，会通知所有找到的记录。格式与 dig 命令类似，但名称末尾不带点（例如：MX 为`10 mx.example.com`，CAA 为`0 issue "example.net"`，HTTPS 为`1 . alpn="h3,h2"`）。查询无响应的服务器时，约需 10 秒才会通知失败。

运行期间及运行后的事件规格请参阅 [OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md) 和 [OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
