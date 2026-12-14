# OnNSLookupComplete

**カテゴリ:** 其他通訊事件

`\![execute,nslookup]`執行成功時觸發。

- **Reference0**: --event 指定的原始字串
- **Reference1**: --host 指定的原始字串
- **Reference2**: 正向查詢時為 lookup，反向查詢時為 reverse
- **Reference3**: 執行結果。正向查詢時為 IP，反向查詢時為主機名稱。指定 --type 等參數直接查詢 DNS 時（\[2.9.48\]），為指定類型的第一筆記錄內容（例如：MX 為`10 mx.example.com`）。
- **Reference4以降** \[2.9.48\]: 僅在指定 --type 等參數直接查詢 DNS 時使用。每筆找到的記錄各佔一個，其中名稱、TTL（秒）、類型、內容及區段以位元組值 1（`\1`）分隔。區段為`answer`、`authority`、`additional`其中之一。除了指定類型之外，也可能包含 CNAME 等相關記錄。內容無法轉換為字串的相關記錄不會包含在內。

**対応:** SSP
