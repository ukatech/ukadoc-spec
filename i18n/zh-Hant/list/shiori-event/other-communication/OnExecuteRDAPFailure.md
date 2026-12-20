# OnExecuteRDAPFailure

**カテゴリ:** 其他通訊事件

使用[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)取得資料時發生錯誤即觸發。Reference與Complete相同。但除了[與OnExecuteHTTPFailure相同](OnExecuteHTTPFailure.md)的差異（Reference3、Reference4、Reference6；僅在指定`--keep-error-body`時才會包含錯誤回應的本文）外，還有下列差異。

- **Reference4**: 失敗原因或HTTP狀態碼（如404）。查詢不存在的網域名稱等情況時，RDAP伺服器會回傳404。失敗原因除了[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)所列的項目外，還有下列項目。另請參閱[\[失敗原因\]](../network-update/caption_updateresultfailure.md)。
  - `paramerror`……查詢格式或`--server=`的指定不正確。未送出查詢。
  - `noserver`……IANA的bootstrap未列出接受該查詢的RDAP伺服器（僅在未指定`--server=`時）。
  - `parse`……已取得bootstrap，但無法讀取。
  - `downloading`……相同查詢已在進行中。

**対応:** SSP 2.9.53
