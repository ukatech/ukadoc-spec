# OnExecuteWhoisFailure

**カテゴリ:** 其他通訊事件

使用 [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) 查詢失敗時觸發。Reference 與 Complete 相同，但有以下差異。

- **Reference3**: 指定 --nofile 選項時為空，否則為儲存目標檔案的完整路徑（不會建立檔案）。
- **Reference4**: 失敗原因。為下列其中一項。另請參閱[\[失敗原因\]](../network-update/caption_updateresultfailure.md)。
  - `paramerror`……查詢的寫法不符，或 `--server=` 的指定不正確。未進行查詢。
  - `timeout`……無法連線或逾時（沒有回應）。
  - `artificial`……因 [`\![cancel,whois-get,クエリ]`](../../sakura-script/misc/bang-cancel-whois-query.md) 等而中斷。
  - `downloading`……相同查詢已在進行中（後發出的查詢會失敗）。
  - `readonly`・`fileio`……無法開啟或寫入儲存目標檔案。
  - `error`……不屬於上述任何情況的失敗。
- **Reference6**: 空。

從 IANA 開始循序查詢時，若只有對第二個以後伺服器的查詢失敗，則不視為失敗，而是透過 [OnExecuteWhoisComplete](OnExecuteWhoisComplete.md) 通知前一個伺服器的回應。

**対応:** SSP 2.9.53
