# OnExecuteWhoisComplete

**カテゴリ:** 其他通訊事件

使用 [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) 正常完成查詢時觸發。Reference 的排列順序與 OnExecuteHTTPComplete 相同，whois 沒有的項目為空。

- **Reference0**: `get`
- **Reference1**: 以 --sync・--async 選項指定的字串。
- **Reference2**: `whois://` 後接查詢的內容（去除前後空白，不會正規化大小寫等）。若網域名稱為 `example.com`，則為 `whois://example.com`。
- **Reference3**: 指定 --nofile 選項時，為取得的資料內容。但換行碼會被替換為位元組值 1。<br />
  否則為取得的檔案完整路徑。
- **Reference4**: 取得結果代碼。成功取得時為 200。失敗時會觸發 [OnExecuteWhoisFailure](OnExecuteWhoisFailure.md)，其 Reference4 包含失敗原因。
- **Reference5**: 空。
- **Reference6**: 回應的伺服器。每筆以 `Whois-Server: ホスト名` 的形式（連接埠不是 43 時為 `ホスト名:ポート`），依查詢順序排列，以位元組值 1 代替換行分隔。從 IANA 開始循序查詢時，第一筆為 `whois.iana.org`，最後一筆為回傳結果的伺服器。指定 `--server=` 時，只有該伺服器一筆。
 
以 --async・--sync 指定以 On 開頭的 ID 時，事件名稱為\[指定的 ID\]（失敗時為\[指定的 ID\]Failure）。

**対応:** SSP 2.9.53
