# `\![execute,rdap-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分類命令

使用[※選項](bang-execute-http-options-URL.note.md)進行RDAP（Registration Data Access Protocol；RFC 9082、9083；whois的後繼協定，透過HTTPS傳回JSON）查詢，並將回應的JSON儲存至檔案。加上`--nofile`即可不建立檔案，透過事件接收內容。<br />
檔案以`rdap_クエリ.json`的名稱儲存於\[執行該命令的ghost資料夾\]/ghost/master/var資料夾中（可透過`--file=`變更）。每個查詢會產生不同的檔案。

取得結果會透過[OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md)通知，失敗時則透過[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)通知。<br />
`--sync`與`--async`的處理方式與`http-get`相同，若兩者皆未指定，指令碼會暫停執行直到處理結束。由於可能需要先取得其他檔案以決定查詢對象，建議加上`--async`。

- 查詢……要查詢的網域名稱、IP位址或AS編號。寫法與[`\![execute,whois-get,...]`](bang-execute-whois-get-query.md)相同（網域名稱為`example.com`，IP位址為`192.0.2.1`、`192.0.2.0/24`、`2001:db8::1`，AS編號為`AS15169`）。格式不符時不會進行查詢，而是將[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4設為`paramerror`並回報失敗。無法查詢RDAP的nameserver或entity。
- 查詢對象……若未指定`--server=`，則從IANA公開的RDAP bootstrap（RFC 9224；<https://data.iana.org/rdap/>的`dns.json`、`ipv4.json`、`ipv6.json`、`asn.json`）中選擇。網域名稱選擇尾端標籤符合最長者，IP位址選擇前綴符合最長者，AS編號選擇範圍符合者；若有https的URL則使用該URL。SSP會快取bootstrap一天，超過一天後會先確認是否有變更再使用（即使確認失敗，若有快取仍會使用）。對於未列於bootstrap中的TLD等，[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4會設為`noserver`（部分ccTLD沒有RDAP，只有whois，此時建議使用`whois-get`）。
- 實際取得的URL是在查詢對象的基底URL後接上`domain/example.com`、`ip/192.0.2.1`或`autnum/15169`。會追蹤重新導向。Accept標頭優先使用`application/rdap+json`（可透過`--accept=`變更）。

可用選項與`http-get`相同。此外，可指定下列選項。

- `--server=サーバー`……要查詢的RDAP伺服器。可指定如`https://rdap.verisign.com/com/v1/`的基底URL，或主機名稱（`rdap.example.net`、`rdap.example.net:8443`；未指定scheme時使用https）。不使用bootstrap。
- `--sync=識別ID`、`--async=識別ID`、`--file=ファイル名`、`--nofile=文字コード`、`--nodescript`、`--timeout=秒数`、`--insecure`、`--header=`、`--accept=`、`--accept-language=`、`--no-cache`、`--info`、`--keep-error-body`、`--progress-notify`、`--ipv4`、`--ipv6`、`--http3`、`--log=`等……參見[※選項](bang-execute-http-options-URL.note.md)。`--streaming`會被忽略。`--insecure`、`--header=`、`--accept=`等僅對查詢對象的資料取得有效，不用於取得bootstrap。

不存在的網域名稱等會由RDAP伺服器以404回應，因此[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4會設為`404`。若要接收此時的JSON（錯誤內容），請加上`--keep-error-body`。<br />
回應內容不會經過格式化。請在ghost端讀取JSON。

執行中的查詢可透過[`\![cancel,rdap-get,クエリ]`](bang-cancel-rdap-query.md)取消。若相同查詢已在進行中，之後發出的查詢不會執行，Reference4會設為`downloading`。

!!! note "註"
    僅能從ghost的指令碼執行（無法從外部SSTP執行，與`http-get`相同）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,rdap-get,example.com,--async=OnRdapDone,--nofile]example.comのRDAPの応答(JSON)を、OnRdapDoneのReference3で受け取る。問い合わせ先は、IANAのbootstrapから選ばれる。
```

```sakurascript
\![execute,rdap-get,AS15169,--server=https://rdap.arin.net/registry/,--file=as15169.json,--async=OnRdapDone]ARINのRDAPサーバーにAS15169を問い合わせ、[実行したゴーストのフォルダ]/ghost/master/var/as15169.jsonに保存する。
```
