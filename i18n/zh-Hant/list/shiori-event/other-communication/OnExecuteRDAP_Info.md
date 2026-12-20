# OnExecuteRDAP_Info

**カテゴリ:** 其他通訊事件

每次使用附有`--info`選項的`rdap-get`取得資料時，無論結果成功或失敗，都會發生一次。[OnExecuteRDAP_SSLInfo](OnExecuteRDAP_SSLInfo.md)發生時，會緊接在其後、[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)或[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)之前通知。無法決定查詢對象而失敗時（如`paramerror`、`noserver`），由於未嘗試取得資料，因此不會發生。

即使使用--async、--sync指定以On開頭的ID，事件名稱也不會替換，始終以此事件通知。

- **Reference0～**: [與OnExecuteHTTPInfo相同](OnExecuteHTTPInfo.md)。Reference1不是取得資料的URL，而是與[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)的Reference2相同（`rdap://クエリ`）。實際取得資料的URL會放在`url_effective`中。

**対応:** SSP 2.9.53
