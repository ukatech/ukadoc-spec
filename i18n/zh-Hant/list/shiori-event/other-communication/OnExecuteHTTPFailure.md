# OnExecuteHTTPFailure

**カテゴリ:** 其他通訊事件

execute-http 取得失敗時發生。Reference 與 Complete 相同，但下列項目有所不同。

- **Reference3**: 有 --nofile 選項時為取得的資料內容，否則為儲存目的地檔案的完整路徑。只有指定 `--keep-error-body` 時才會包含錯誤回應（如 4xx、5xx）的本文；未指定時，--nofile 的內容為空，--file 的檔案內容則不變。\[2.9.47\]
- **Reference4**: 失敗原因或 HTTP 狀態碼（如 404、500）。原因包括 timeout、fileio、readonly、artificial（中斷）、parse、virusdetect、toomanyredirect、downloading、paramerror、error。另請參閱[\[失敗原因\]](../network-update/caption_updateresultfailure.md)。
- **Reference6**: 收到回應時的回應標頭。無論是否指定 --keep-error-body 都會包含。

\[2.8.90\] 若已在取得相同 URL，後發出的請求不會執行，並會發生此事件（Reference4=downloading）。在此之前，標籤會被靜默忽略。

**対応:** SSP / Ninix
