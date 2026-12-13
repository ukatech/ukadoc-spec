# http/rss/ical/websocket 選項

- **--accept=Accept 請求標頭的內容 \[2.7.34\]**: 指定用來表示可接受的 Content-Type 格式的 Accept 標頭。
- **--accept-language=Accept-Language 請求標頭的內容 \[2.7.34\]**: 指定用來控制國際化相關行為的 Accept-Language 標頭。
- **--async=識別 ID**: 不等待處理完成，繼續執行 Sakura Script，並在處理完成後通知事件。<br />
  HTTP 使用 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 使用 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 使用 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  WebSocket 在連線、接收及斷線等時機觸發 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（因為一律以非同步方式運作，無法使用 --sync）。<br />
  指定不以 On 開頭的 ID 時，會觸發上述名稱的事件。<br />
  指定以 On 開頭的 ID 時，HTTP/RSS/iCal 會觸發 \[指定的ID\]（成功）/\[指定的ID\]Failure（失敗）。WebSocket 會觸發 \[指定的ID\]Open/\[指定的ID\]（接收）/\[指定的ID\]Reconnect/\[指定的ID\]Close/\[指定的ID\]Failure。<br />
  例如：--async=OnExample 時，HTTP/RSS/iCal→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 類事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不受此規則影響，即使指定以 On 開頭的 ID，仍一律以上述事件名稱通知。<br />
  若要暫停 Sakura Script 的處理，請改寫為 --sync（不適用於 WebSocket）。
- **--authorization=Authorization 請求標頭的內容 \[2.6.37\]**: 在 OAuth 等必須使用 Authorization 標頭的情況下預先設定。
- **--cookie=Cookie 資料**: 指定 Cookie 資料，必要時可直接指定 OnExecuteHTTPComplete 的 Reference5 值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 僅限 http-post。指定以何種格式傳送 param 指定的參數。<br />
  未指定時為 application/x-www-form-urlencoded。<br />
  請注意，依指定格式不同，param 的寫法可能受到限制。<br />
  從 \[2.6.37\] 起，此資訊會直接反映在 Content-Type 請求標頭中。
- **--expand 或 --expand=天數 \[2.8.90\]**: 僅限 ical-get/ical-post。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)。<br />
  展開 RRULE 定義的重複規則，每次「發生」各回傳一筆。指定天數時，該值會作為省略 --to 時的期間長度（預設為 30 天）。
- **--file=檔案名稱**: 指定取得資料的儲存名稱。儲存於 \[執行的 ghost 資料夾\]/ghost/master/var/檔案名稱。
- **--from=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的期間起始日。省略時為當日。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的下限（從當日 0 時起）。省略時無下限。
- **--header=SomeHeader: 請求標頭的內容 \[2.6.40\]**: 設定任意名稱的請求標頭。名稱與內容之間的冒號不可省略。<br />
  由於會覆寫 SSP 提供的標頭資訊，使用時請注意指定內容不可互相矛盾。
- **--http3 \[2.9.47\]**: 透過 HTTP/3(QUIC) 連線。此選項沒有值，預設不使用 HTTP/3（使用 HTTP/1.1，或由伺服器選擇 HTTP/2）。這是為了相容性而明確指定的選項，適合 ghost 更新等較不頻繁的通訊。只有 DNS 的 HTTPS 記錄(RFC 9460) 中 alpn 包含 h3 的主機才會透過 QUIC 連線（Windows 11 以後）。若沒有記錄、未通告 h3、查詢失敗、以 IP 位址指定，或使用 Windows 10 以前的版本，則不嘗試 QUIC，而以 HTTP/2 或 HTTP/1.1 通訊。若無法透過 QUIC 連線，只要尚未送出請求，也會改以 HTTP/2 或 HTTP/1.1 繼續。<br />
  若因 UDP 不通或 QUIC 交握未成功等原因而無法建立 QUIC 連線，僅在尚未送出請求時，改用 TCP(HTTP/2 或 HTTP/1.1) 繼續取得資料。此後在 SSP 結束之前，不會再對該伺服器（主機與連接埠）嘗試 HTTP/3。請求送出後發生的失敗不會切換，而是進行一般重試。<br />
  設定 SOCKS 或代理伺服器時，以及 WebSocket、http（無 TLS）的情況下，此選項會被忽略，不會使用 HTTP/3。由於 QUIC 使用 UDP，若防火牆封鎖 UDP，第一次連線時會等待數秒後才切換至 TCP。
- **--info \[2.9.47\]**: 每次取得資料時通知傳輸資訊（狀態碼、重新導向、所需時間、接收大小等；名稱與 cURL 的 `-w` 變數相同）。此選項沒有值，HTTP 以 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 以 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 以 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、WebSocket 以 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。未指定時不會通知。<br />
  無論成功或失敗都會通知，在 SSLInfo 類事件之後、Complete 或 Failure 之前觸發。即使透過 --async、--sync 指定以 On 開頭的 ID，事件名稱也不會改變。
- **--insecure \[2.7.34\]**: 跳過 TLS 憑證驗證。
- **--keep-error-body \[2.9.47\]**: 錯誤回應（4xx、5xx 等狀態非 200、202、203 的回應）的本文也會透過與正常時相同的途徑接收。若指定 --file，則存入該檔案；若指定 --nofile，則存入記憶體（Reference3）。--sync 與 --async 的行為相同。<br />
  未指定時，錯誤回應的本文會讀取後捨棄，不予儲存。從 \[2.9.47\] 起，--async 也不再儲存（此前的 --async 一律儲存錯誤回應本文）。使用錯誤回應本文的 ghost 請加上此選項。<br />
  與 --file 一起指定時，錯誤回應本文會取代該檔案原有的內容。若只想查看本文，建議使用 --nofile。<br />
  轉送（3xx）、驗證（401）、無本文的回應（HEAD、204、304）的處理方式不變。[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（狀態碼）與 Reference6（回應標頭）不論是否指定此選項都會填入。不適用於 WebSocket。
- **--limit=筆數 \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的最大筆數。省略時為 200 筆，指定 0 則不設上限。<br />
  只指定 --limit 時，會進入以當日為起始日的期間模式。若 --from、--to、--expand、--limit 均未指定，則筆數也無上限（回傳全部）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，只有指定時才會依新到舊的順序截取指定筆數。省略或指定 0 時不設上限，且只指定 --limit 不會篩選期間。
- **--log=檔案名稱**: 將與伺服器的所有通訊內容記錄至日誌。主要用於開發時的除錯。
- **--nodescript**: 不顯示線上狀態及下載進度。
- **--nofile=參數（字元編碼） \[2.5.77\]**: 不建立暫存檔，將取得的資料展開至記憶體中，並存入事件的 Reference3。<br />
  參數指定解讀取得資料時使用的字元編碼。未指定時視為 UTF-8。<br />
  由於 Reference 不能包含換行，換行碼會轉換為位元組值 1。<br />
  可取得的大小上限為 128KB。<br />
  \[2.8.90\] 在 rss-get/rss-post、ical-get/ical-post 中，由於解析需要檔案，因此會忽略此指定。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，避免使用快取。
- **--param=參數**: 指定 get/post/put 的參數。可以指定多次。<br />
  multipart/form-data 時：<br />
  　依需要的次數重複使用 --param=欄位名稱=資料 的格式。<br />
  　例如： --param=message_body=資料<br />
  application/x-www-form-urlencoded 時：<br />
  　重複使用 --param=欄位名稱=資料 的格式時，以 & 串接所有資料後傳送至伺服器。<br />
  　其他情況下，以換行字元(CRLF) 串接所有資料後傳送至伺服器（舊版相容處理）。<br />
  指定其他 content-type 時：<br />
  　定義多次時，以換行字元(CRLF) 串接所有資料後傳送至伺服器。
- **--param-charset=字元編碼**: 指定字元編碼，例如 Shift_JIS、EUC-JP、UTF-8，預設為 UTF-8。
- **--param-input-file=檔案名稱 \[2.6.40\]**: 要傳送無法完全以 --param 選項指定的大量資料時，指定存放傳送資料的檔案。<br />
  若指定的不是絕對路徑，則解讀為相對於 \[執行的 ghost 資料夾\]/ghost/master/ 的路徑。<br />
  請勿同時指定 --param。<br />
  基本上不會處理內容，因此字元編碼及編碼等須由使用者自行負責。<br />
  但僅在 multipart/form-data 時，會讀取第一行並將其解讀為欄位間的分隔符。<br />
  指定的檔案路徑僅限 SSP 管轄範圍內（SSP.exe 所在位置及其下層，或指定用來列舉 ghost 等項目的資料夾及其下層）。
- **--progress-notify \[2.6.44\]**: 下載處理期間，通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 時為 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]）；若事件 ID 以 On 開頭，則通知在其後加上 Progress 的事件。<br />
  指定以 On 開頭的 ID 時，會改為觸發 SHIORI Event \[指定的ID\]Progress。<br />
  例如：--async=OnExample 時為 OnExampleProgress<br />
  由於下載處理期間會逐次進行事件通知處理，下載速度會降低。<br />
  此外，輸出至檔案時，通知事件時會暫時關閉檔案，收到回應後再重新開啟，因此請注意下載速度會進一步降低。
- **--streaming 或 --streaming=種類 \[2.8.14\]**: 指定 HTTP 請求的串流處理。--streaming=sse 使用 Server-Sent Events，--streaming=text 使用以換行分隔的串流（NDJSON 等）<br />
  未指定種類而使用 --streaming 時，會依伺服器回應的 Content-Type 進行適當的串流處理。<br />
  收到資料時會通知 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件；若事件 ID 以 On 開頭，則通知如 OnHogehogeStreaming 一般在其後加上 Streaming 的事件。
- **--sync=識別 ID \[2.6.44\]**: 除了會暫停 Sakura Script 的執行並等待處理完成外，行為與指定 --async 相同。
- **--timeout=秒數**: 指定等待回應的時間（※不是下載所需時間）。最多 300 秒。<br />
  若在指定秒數內沒有回應，會通知 SHIORI 事件「OnExecuteHTTPFailure」，且 Reference4 中會填入「timeout」。
- **--to=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的期間結束日（包含當日）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的上限（至當日結束為止）。省略時無上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 連線時使用的 Sec-Websocket-Protocol 標頭。未指定時不會傳送此標頭。
