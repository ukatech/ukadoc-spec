# http/rss/ical/websocket 選項

- **--accept=Accept 請求標頭的內容 \[2.7.34\]**: 指定用來設定可接受的 Content-Type 格式的 Accept 標頭。
- **--accept-language=Accept-Language 請求標頭的內容 \[2.7.34\]**: 指定用來控制國際化相關行為的 Accept-Language 標頭。
- **--async=識別 ID**: 不等待處理完成，繼續執行 Sakura Script，並在處理完成後通知事件。<br />
  HTTP 的情況為 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 的情況為 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 的情況為 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  WebSocket 的情況會在連線、接收、斷線等時機發生 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（因為一律非同步運作，無法使用 --sync）。<br />
  指定不以 On 開頭的 ID 時，會發生上述事件名稱對應的事件。<br />
  指定以 On 開頭的 ID 時，HTTP/RSS/iCal 會發生 \[指定的 ID\]（成功）/\[指定的 ID\]Failure（失敗）。WebSocket 會發生 \[指定的 ID\]Open/\[指定的 ID\]（接收）/\[指定的 ID\]Reconnect/\[指定的 ID\]Close/\[指定的 ID\]Failure。<br />
  例如：--async=OnExample 時，HTTP/RSS/iCal→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 系列事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不適用此規則，即使指定以 On 開頭的 ID，也一律以上述事件名稱通知。<br />
  若要暫停 Sakura Script 的處理，請改寫為 --sync（不適用於 WebSocket）。
- **--authorization=Authorization 請求標頭的內容 \[2.6.37\]**: OAuth 等需要 Authorization 標頭時，預先設定。
- **--cookie=Cookie 資料**: Cookie 的資料，必要時直接指定 OnExecuteHTTPComplete 的 Reference5 值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 僅限 http-post。指定以何種格式傳送 param 指定的參數。<br />
  未指定時為 application/x-www-form-urlencoded。<br />
  請注意，依指定格式不同，param 的寫法會有所限制。<br />
  自 \[2.6.37\] 起，此資訊會直接反映在 Content-Type 請求標頭中。
- **--expand 或 --expand=天數 \[2.8.90\]**: 僅限 ical-get/ical-post。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)。<br />
  展開 RRULE 的重複規則，每次「發生」各回傳一筆。指定天數時，該值為省略 --to 時的期間長度（預設 30 天）。
- **--file=檔案名稱**: 指定取得資料的儲存檔名。儲存至 \[執行的 ghost 資料夾\]/ghost/master/var/檔案名稱。
- **--from=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)和[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的期間開始日。省略時為當日。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的下限（從當日 0 時起）。省略時無下限。
- **--header=SomeHeader: 請求標頭的內容 \[2.6.40\]**: 設定任意名稱的請求標頭。名稱與內容之間的冒號不可省略。<br />
  由於會覆寫 SSP 提供的標頭資訊，使用時請注意指定內容不得互相矛盾。
- **--http3 \[2.9.47\]**: 使用 HTTP/3(QUIC) 連線。此選項不帶值，預設不使用 HTTP/3（使用 HTTP/1.1，或由伺服器選擇 HTTP/2）。這是為了相容性而明確指定的選項，適用於 ghost 更新等不太頻繁的通訊。僅在主機的 DNS HTTPS 記錄（RFC 9460）的 alpn 包含 h3 時使用 QUIC 連線（Windows 11 以後版本）。若沒有記錄、未通告 h3、查詢失敗、以 IP 位址指定，或使用 Windows 10 以前版本，則不嘗試 QUIC，改用 HTTP/2 或 HTTP/1.1 通訊。即使無法以 QUIC 連線，若尚未傳送請求，也會改用 HTTP/2 或 HTTP/1.1 繼續。<br />
- **--http3-only \[2.9.47\]**: 不檢查 DNS HTTPS 記錄，僅使用 HTTP/3(QUIC) 連線。此選項不帶值。沒有 HTTPS 記錄的伺服器、以 IP 位址指定的伺服器，以及 Windows 10 也能使用 HTTP/3。無法以 QUIC 連線時，不會切換至 HTTP/2 或 HTTP/1.1，而是直接失敗。設定使用 proxy、`http://`、WebSocket 等無法使用 QUIC 的連線也會失敗。與 `--http3` 同時指定時，以此選項為優先。<br />
  因 UDP 無法通過或 QUIC 交握未完成等原因而無法建立 QUIC 連線時，僅在傳送請求前，會改用 TCP（HTTP/2 或 HTTP/1.1）繼續取得資料。此後直到結束 SSP 前，不再對該伺服器（主機和連接埠）嘗試 HTTP/3。傳送請求後發生失敗時不會切換，而是進行一般重試。<br />
  設定使用 SOCKS 或 proxy 時，以及 WebSocket、http（不使用 TLS）連線會忽略此選項，不使用 HTTP/3。由於 QUIC 使用 UDP，若防火牆封鎖 UDP，首次連線會等待數秒後才切換至 TCP。
- **--info \[2.9.47\]**: 每次取得資料時通知傳輸資訊（狀態碼、重新導向、所需時間、接收大小等，名稱與 cURL 的 `-w` 變數相同）。此選項不帶值，HTTP 透過 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 透過 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 透過 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、WebSocket 透過 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。未指定時不會通知。<br />
  無論成功或失敗都會通知，並在 SSLInfo 系列事件之後、Complete 或 Failure 之前發生。即使透過 --async 或 --sync 指定以 On 開頭的 ID，事件名稱也不會改變。
- **--insecure \[2.7.34\]**: 略過 TLS 憑證驗證。
- **--keep-error-body \[2.9.47\]**: 以與正常回應相同的途徑取得錯誤回應（4xx、5xx 等狀態碼非 200、202、203 的回應）的本文。指定 --file 時存入該檔案，指定 --nofile 時存入記憶體（Reference3）。--sync 和 --async 的行為相同。<br />
  未指定時，錯誤回應的本文會讀取後捨棄，不予儲存。自 \[2.9.47\] 起，--async 也不再儲存（此前的 --async 一律會儲存錯誤回應的本文）。使用錯誤回應本文的 ghost 請加上此選項。<br />
  與 --file 一同指定時，錯誤回應的本文會取代該檔案原有的內容。若只想查看本文，可使用 --nofile。<br />
  重新導向（3xx）、認證（401）、無本文的回應（HEAD、204、304）的處理方式不變。無論是否指定此選項，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（狀態碼）和 Reference6（回應標頭）都會填入資料。不適用於 WebSocket。
- **--limit=筆數 \[2.8.90\]**: 僅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)和[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的最大筆數。省略時為 200 筆，指定 0 時不設上限。<br />
  僅指定 --limit 時，會進入以當日為開始日的期間模式。若 --from、--to、--expand、--limit 均未指定，則筆數也沒有上限（回傳全部）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，僅在指定時依新到舊的順序截取指定筆數。省略或指定 0 時不設上限，且僅指定 --limit 不會篩選期間。
- **--log=檔案名稱**: 將與伺服器的所有通訊內容記錄至日誌。主要用於開發時除錯。
- **--nodescript**: 不顯示線上狀態與下載進度。
- **--nofile=參數（字元編碼） \[2.5.77\]**: 不建立暫存檔，直接在記憶體中展開取得的資料，並存入事件的 Reference3。<br />
  參數指定解讀取得資料時應使用的字元編碼。未指定時視為 UTF-8。<br />
  由於 Reference 不能包含換行，換行字元會轉換為位元組值 1。<br />
  可取得的大小上限為 128KB。<br />
  \[2.8.90\] rss-get/rss-post 和 ical-get/ical-post 需要檔案進行解析，因此會忽略此選項。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，抑制快取的使用。
- **--param=參數**: 指定 get/post/put 的參數。可指定多次。<br />
  multipart/form-data 的情況：<br />
  　依需要的次數重複指定 --param=欄位名稱=資料 格式。<br />
  　例如： --param=message_body=資料<br />
  application/x-www-form-urlencoded 的情況：<br />
  　重複指定 --param=欄位名稱=資料 格式達所需次數時，會以 & 串接全部內容後傳送至伺服器。<br />
  　其他情況下，會以換行字元（CRLF）串接全部內容後傳送至伺服器（舊版相容處理）。<br />
  指定其他 content-type 的情況：<br />
  　定義多筆時，會以換行字元（CRLF）串接全部內容後傳送至伺服器。
- **--param-charset=字元編碼**: 指定字元編碼，例如 Shift_JIS、EUC-JP、UTF-8，預設為 UTF-8。
- **--param-input-file=檔案名稱 \[2.6.40\]**: 要傳送無法完全透過 --param 選項指定的大量資料時，指定存放傳送資料的檔案。<br />
  若指定的不是絕對路徑，會解讀為相對於 \[執行的 ghost 資料夾\]/ghost/master/ 的路徑。<br />
  請勿同時指定 --param。<br />
  基本上不會處理內容，因此字元編碼及資料編碼等須由使用端自行負責。<br />
  但僅在 multipart/form-data 的情況下，會讀取第一行並將其解讀為欄位間的分隔符。<br />
  指定的檔案路徑僅限 SSP 管轄範圍內（SSP.exe 所在位置以下，或指定用來列舉 ghost 等項目的資料夾以下）。
- **--progress-notify \[2.6.44\]**: 下載處理期間通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 的情況為 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]），或在事件 ID 以 On 開頭時通知其後附加 Progress 的事件。<br />
  指定以 On 開頭的 ID 時，會改為發生 SHIORI Event \[指定的 ID\]Progress。<br />
  例如：--async=OnExample 時為 OnExampleProgress<br />
  由於下載處理期間會逐次進行事件通知，因此下載速度會降低。<br />
  此外，輸出至檔案時，通知事件時會暫時關閉檔案，並在收到回應後重新開啟檔案，請注意這會進一步降低下載速度。
- **--streaming 或 --streaming=種類 \[2.8.14\]**: 指定 HTTP 請求的串流處理。 --streaming=sse 為 Server-Sent Events， --streaming=text 為以換行分隔的串流（例如 NDJSON）<br />
  未指定種類而使用 --streaming 時，會依伺服器回應的 Content-Type 適當進行串流處理。<br />
  收到的資料會透過 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件通知，或在事件 ID 以 On 開頭時，透過如 OnHogehogeStreaming 般在後方附加 Streaming 的事件通知。
- **--sync=識別 ID \[2.6.44\]**: 除了會暫停 Sakura Script 的執行以等待處理完成外，行為與指定 --async 相同。
- **--timeout=秒數**: 指定等待回應的時間（※不是下載所需時間）。最長 300 秒。<br />
  若在指定秒數內沒有回應，會通知 SHIORI 事件「OnExecuteHTTPFailure」，並在 Reference4 中填入「timeout」。
- **--to=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)和[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的期間結束日（包含當日）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的上限（至當日結束為止）。省略時無上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 連線時使用的 Sec-Websocket-Protocol 標頭。未指定時不會傳送此標頭。
