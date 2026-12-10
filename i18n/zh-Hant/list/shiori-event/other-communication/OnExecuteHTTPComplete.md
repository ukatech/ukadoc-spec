# OnExecuteHTTPComplete

**カテゴリ:** 其他通訊事件

execute-http 成功完成取得時發生。

- **Reference0**: post/get/head/put/delete/patch/options 其中之一
- **Reference1**: 以 --sync・--async 選項指定的字串。
- **Reference2**: 目標 URL。
- **Reference3**: 有 --nofile 選項時，為取得的資料內容。但換行碼會替換為位元組值 1。<br />
  否則為取得的檔案完整路徑。
- **Reference4**: 取得結果代碼。成功取得時為 200。失敗時會發生 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)，其 Reference4 中會包含失敗原因或狀態碼。另請參閱[\[失敗原因\]](../network-update/caption_updateresultfailure.md)。
- **Reference5**: Cookie 字串。
- **Reference6**: 收到的所有回應標頭。以位元組值 1 代替換行分隔。 \[2.6.40\]

**対応:** SSP / Ninix
