# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分類指令

指定主機名稱時查詢 IP，指定 IP 時查詢主機名稱。支援 IPv6。<br />
參數如下。

- --host=主機名稱或 IP
- --event=事件或識別碼……指定以 On 開頭的字串時，會觸發該事件（而非後述的事件）
- --type=記錄類型 \[2.9.48\]……向 DNS 查詢指定類型的記錄。可指定`A`、`AAAA`、`NS`、`CNAME`、`SOA`、`PTR`、`MX`、`TXT`、`SRV`、`SVCB`、`HTTPS`、`CAA`，不區分大小寫。也可以指定編號（如`65`或`TYPE65`）。其他類型（如`TLSA`或`DNSKEY`）會失敗。省略時，若指定 IP 則為`PTR`（反向查詢），若指定主機名稱則為`A`。
- --server=DNS 伺服器 \[2.9.48\]……要查詢的 DNS 伺服器。須為 IPv4 位址或主機名稱，無法指定 IPv6 伺服器。省略時會查詢 Windows 中設定的伺服器。
- --tcp \[2.9.48\]……僅使用 TCP 查詢。沒有值。
- --norecurse \[2.9.48\]……不要求遞迴查詢。沒有值。結果依伺服器而異。

只有指定 --type、--server、--tcp、--norecurse 其中之一時，才會直接查詢 DNS。若都未指定，則會和以往一樣透過 Windows 名稱解析（也會使用 hosts 檔案等）只查詢一個 IP 或主機名稱。<br />
直接查詢 DNS 時，會通知所有找到的記錄。格式與 dig 指令相近，但名稱末尾不加句點（例如：MX 為`10 mx.example.com`、CAA 為`0 issue "example.net"`、HTTPS 為`1 . alpn="h3,h2"`）。查詢未回應的伺服器時，約需 10 秒才會收到失敗通知。

執行期間及執行後的事件規格請參閱 [OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md) 及 [OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
