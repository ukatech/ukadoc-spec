# OnNSLookupFailure

**カテゴリ:** 其他通訊事件

`\![execute,nslookup]`執行失敗時觸發。

- **Reference0**: --event 指定的原始字串
- **Reference1**: --host 指定的原始字串
- **Reference2**: 正向查詢時為 lookup，反向查詢時為 reverse
- **Reference3** \[2.9.48\]: 僅在指定 --type 等參數直接查詢 DNS 時使用。失敗原因為下列其中之一。
  - `nxdomain`: 該名稱不存在
  - `nodata`: 名稱存在，但沒有該類型的記錄
  - `servfail`: 伺服器回傳失敗
  - `refused`: 伺服器拒絕查詢
  - `timeout`: 伺服器未回應
  - `empty`: 成功但結果為空（例如在 Windows 10 查詢 HTTPS 時）
  - `invalid`: 名稱不正確，或針對 IP 指定了 PTR 以外的類型
  - `unsupported`: 指定了無法查詢的類型
  - `unreadable`: 無法將指定類型的記錄內容轉換為字串
  - `badserver`: --server 指定的伺服器無法解析為 IPv4 位址
  - `failed`: 其他失敗

**対応:** SSP
