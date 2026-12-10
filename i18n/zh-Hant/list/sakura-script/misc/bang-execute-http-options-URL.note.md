# http/rss/ical/websocket 選項

- **--accept=Accept 請求標頭的內容 \[2.7.34\]**: 指定用來設定可接受之 Content-Type 格式的 Accept 標頭。
- **--accept-language=Accept-Language 請求標頭的內容 \[2.7.34\]**: 指定用來控制國際化相關行為的 Accept-Language 標頭。
- **--async=識別 ID**: 不等待處理完成，直接繼續執行 Sakura Script，並在處理完成後通知事件。<br />
  HTTP 的情況為 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 的情況為 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 的情況為 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  WebSocket 會在連線、接收及斷線等時機觸發 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（由於一律以非同步方式運作，無法套用 --sync）。<br />
  指定不以 On 開頭的 ID 時，會觸發上述名稱的事件。<br />
  指定以 On 開頭的 ID 時，HTTP/RSS/iCal 會觸發 \[指定的ID\]（成功）/\[指定的ID\]Failure（失敗）。WebSocket 會觸發 \[指定的ID\]Open/\[指定的ID\]（接收）/\[指定的ID\]Reconnect/\[指定的ID\]Close/\[指定的ID\]Failure。<br />
  例：--async=OnExample 時，HTTP/RSS/iCal→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 類事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不受此規則影響，即使指定以 On 開頭的 ID，也一律以上述事件名稱通知。<br />
  若要暫時中斷 Sakura Script 的處理，請改用 --sync（不適用於 WebSocket）。
- **--authorization=Authorization 請求標頭的內容 \[2.6.37\]**: 在 OAuth 等必須使用 Authorization 標頭的情況下，預先設定此選項。
- **--cookie=Cookie 資料**: 指定 Cookie 資料，必要時可直接指定 OnExecuteHTTPComplete 的 Reference5 值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 僅限 http-post。指定以何種格式傳送 param 指定的參數。<br />
  未指定時為 application/x-www-form-urlencoded。<br />
  請注意，param 的寫法依指定格式可能有所限制。<br />
  從 \[2.6.37\] 起，此資訊會直接反映在 Content-Type 請求標頭中。
- **--expand 或 --expand=天數 \[2.8.90\]**: 僅限 ical-get/ical-post。參見[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)。<br />
  展開 RRULE 定義的重複規則，每次「發生」各回傳一筆。指定天數時，該值會成為省略 --to 時的期間長度（預設 30 天）。
- **--file=檔案名稱**: 指定取得資料的儲存檔名。儲存於 \[執行此操作的 ghost 資料夾\]/ghost/master/var/檔案名稱。
- **--from=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。參見[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的開始日期。省略時為當日。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新時間的下限（從當日 0 時起）。省略時無下限。
- **--header=SomeHeader: 請求標頭的內容 \[2.6.40\]**: 設定任意名稱的請求標頭。名稱與內容之間必須以冒號分隔。<br />
  由於會覆寫 SSP 提供的標頭資訊，使用時請注意指定的內容不要互相矛盾。
- **--info \[2.9.47\]**: 每次取得資料時，通知傳輸資訊（狀態碼、重新導向、所需時間、接收大小等；名稱與 cURL 的 `-w` 變數相同）。此選項不帶值；HTTP 以 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 以 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 以 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、WebSocket 以 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。未指定時不會通知。<br />
  無論成功或失敗都會通知，在 SSLInfo 類事件之後、Complete 或 Failure 之前觸發。即使以 --async 或 --sync 指定以 On 開頭的 ID，事件名稱也不會改變。
- **--insecure \[2.7.34\]**: 跳過 TLS 憑證驗證。
- **--keep-error-body \[2.9.47\]**: 錯誤回應（例如 4xx 或 5xx，即狀態碼非 200、202、203 的回應）的本文也會透過與成功時相同的途徑接收。指定 --file 時存入該檔案，指定 --nofile 時存入記憶體（Reference3）。--sync 與 --async 的行為相同。<br />
  未指定時，錯誤回應的本文會讀取後丟棄，不予儲存。從 \[2.9.47\] 起，--async 也不再儲存（此前的 --async 一律會儲存錯誤回應的本文）。使用錯誤回應本文的 ghost 請加上此選項。<br />
  與 --file 一起指定時，錯誤回應的本文會取代該檔案原有的內容。若只想查看本文，建議使用 --nofile。<br />
  重新導向（3xx）、驗證（401）及無本文回應（HEAD、204、304）的處理方式不變。無論是否指定此選項，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（狀態碼）與 Reference6（回應標頭）都會有值。不適用於 WebSocket。
- **--limit=筆數 \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。參見[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的最大筆數。省略時為 200 筆，指定 0 時則不設上限。<br />
  若只指定 --limit，會進入以當日為開始日期的期間模式。若 --from、--to、--expand、--limit 均未指定，則筆數也沒有上限（回傳全部）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，僅於指定時依時間由新到舊限制筆數。省略或指定 0 時不設上限，即使只指定 --limit 也不會篩選期間。
- **--log=檔案名稱**: 將與伺服器的所有通訊內容記錄至日誌。主要用於開發時的除錯。
- **--nodescript**: 不顯示連線狀態與下載進度。
- **--nofile=參數（字元編碼） \[2.5.77\]**: 不建立暫存檔，而是在記憶體中展開取得的資料，並存入事件的 Reference3。<br />
  參數指定用於解讀取得資料的字元編碼。未指定時視為 UTF-8。<br />
  由於 Reference 不能包含換行，換行字元會轉換為位元組值 1。<br />
  可取得的大小上限為 128KB。<br />
  \[2.8.90\] rss-get/rss-post、ical-get/ical-post 需要檔案進行解析，因此會忽略此選項。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，抑制快取的使用。
- **--param=參數**: 指定 get/post/put 的參數。可指定多次。<br />
  multipart/form-data 時：<br />
  　依需要的次數重複指定 --param=欄位名稱=資料 的格式。<br />
  　例： --param=message_body=資料<br />
  application/x-www-form-urlencoded 時：<br />
  　重複指定所需數量的 --param=欄位名稱=資料 格式時，會以 & 串接全部內容後傳送至伺服器。<br />
  　其他情況則以換行字元（CRLF）串接全部內容後傳送至伺服器（為相容舊版的處理方式）。<br />
  指定其他 content-type 時：<br />
  　指定多筆時，會以換行字元（CRLF）串接全部內容後傳送至伺服器。
- **--param-charset=字元編碼**: 指定字元編碼，例如 Shift_JIS、EUC-JP、UTF-8；預設為 UTF-8。
- **--param-input-file=檔案名稱 \[2.6.40\]**: 若要傳送無法以 --param 選項完整指定的大量資料，請指定存放傳送資料的檔案。<br />
  若指定的不是絕對路徑，會解讀為相對於 \[執行此操作的 ghost 資料夾\]/ghost/master/ 的路徑。<br />
  請勿同時指定 --param。<br />
  基本上不會處理檔案內容，因此字元編碼或編碼等事項應由使用端自行負責。<br />
  但僅在 multipart/form-data 時，會讀取第一行並將其解讀為欄位之間的分隔符。<br />
  指定的檔案路徑限於 SSP 管轄範圍內（SSP.exe 所在位置以下，或指定用於列舉 ghost 等項目的資料夾以下）。
- **--progress-notify \[2.6.44\]**: 下載處理期間會通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 時為 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]），若事件 ID 以 On 開頭，則通知在其後加上 Progress 的事件。<br />
  指定以 On 開頭的 ID 時，會觸發 SHIORI Event \[指定的ID\]Progress，取代上述事件。<br />
  例：--async=OnExample 時為 OnExampleProgress<br />
  由於下載處理期間會不斷執行事件通知處理，因此下載速度會降低。<br />
  此外，輸出至檔案時，通知事件時會暫時關閉檔案，收到回應後再重新開啟，因此請注意下載速度會進一步降低。
- **--streaming 或 --streaming=類型 \[2.8.14\]**: 指定 HTTP 請求的串流處理。 --streaming=sse 為 Server-Sent Events， --streaming=text 為以換行分隔的串流（例如 NDJSON）<br />
  若未指定類型而只寫 --streaming，則依伺服器回應的 Content-Type 適當地進行串流處理。<br />
  收到的資料會透過 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件通知；若事件 ID 以 On 開頭，則會通知如 OnHogehogeStreaming 這般在其後加上 Streaming 的事件。
- **--sync=識別 ID \[2.6.44\]**: 除了會暫停 Sakura Script 的執行以等待處理完成之外，行為與指定 --async 相同。
- **--timeout=秒數**: 指定等待回應的時間（※並非下載所需時間）。最長 300 秒。<br />
  若在指定秒數內未收到回應，會通知 SHIORI 事件「OnExecuteHTTPFailure」，且 Reference4 的值為「timeout」。
- **--to=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。參見[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的結束日期（包含當日）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新時間的上限（至當日結束為止）。省略時無上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 連線時使用的 Sec-Websocket-Protocol 標頭。未指定時，不會傳送此標頭。
