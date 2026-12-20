# OnExecuteRDAPComplete

**カテゴリ:** 其他通訊事件

使用[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)成功取得資料時發生。Reference的排列順序與OnExecuteHTTPComplete相同。

- **Reference0**: `get`
- **Reference1**: 以--sync、--async選項指定的字串。
- **Reference2**: `rdap://`後接查詢內容（去除前後空白）。例如網域名稱為`example.com`時，值為`rdap://example.com`。這不是實際取得資料的URL（實際URL可透過--info的`url_effective`得知）。
- **Reference3**: 指定--nofile選項時，為取得的JSON內容。但換行字元會替換為位元組值1。<br />
  否則為取得的檔案完整路徑。
- **Reference4**: 取得結果代碼。成功取得時為200。失敗時會發生[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)，其Reference4包含失敗原因或狀態碼。
- **Reference5**: Cookie字串。
- **Reference6**: 收到的所有回應標頭。以位元組值1取代換行分隔。

使用--async、--sync指定以On開頭的ID時，事件名稱為\[指定的ID\]（失敗時為\[指定的ID\]Failure）。

**対応:** SSP 2.9.53
