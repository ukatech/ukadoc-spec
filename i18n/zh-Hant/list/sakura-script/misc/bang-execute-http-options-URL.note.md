# http/rss/ical/websocket 選項

- **--accept=Accept 請求標頭的內容 \[2.7.34\]**: 指定用來表示可接受的 Content-Type 格式的 Accept 標頭。
- **--accept-language=Accept-Language 請求標頭的內容 \[2.7.34\]**: 指定用來控制國際化相關行為的 Accept-Language 標頭。
- **--async=識別 ID**: 不等待處理完成，繼續執行 Sakura Script，並在處理完成後通知事件。<br />
  HTTP 的情況為 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 的情況為 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 的情況為 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  WebSocket 的情況下，會在連線、接收、斷線等時機發生 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（由於一律非同步運作，無法使用 --sync）。<br />
  指定不以 On 開頭的 ID 時，會發生上述事件名稱所對應的事件。<br />
  指定以 On 開頭的 ID 時，HTTP/RSS/iCal 會發生 \[指定的 ID\]（成功）/\[指定的 ID\]Failure（失敗）。WebSocket 會發生 \[指定的 ID\]Open/\[指定的 ID\]（接收）/\[指定的 ID\]Reconnect/\[指定的 ID\]Close/\[指定的 ID\]Failure。<br />
  例：--async=OnExample 時，HTTP/RSS/iCal→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 類事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不適用此規則，即使指定以 On 開頭的 ID，也一律以上述事件名稱通知。<br />
  若要暫停 Sakura Script 的處理，請改寫為 --sync（不適用於 WebSocket）。
- **--authorization=Authorization 請求標頭的內容 \[2.6.37\]**: OAuth 等需要 Authorization 標頭的情況下，預先設定此標頭。
- **--cookie=Cookie 資料**: 指定 Cookie 資料，必要時可直接指定 OnExecuteHTTPComplete 的 Reference5 值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 僅限 http-post。指定以何種格式傳送 param 指定的參數。<br />
  未指定時為 application/x-www-form-urlencoded。<br />
  請注意，依指定格式不同，param 的寫法可能受到限制。<br />
  自 \[2.6.37\] 起，這項資訊會直接反映在 Content-Type 請求標頭中。
- **--expand 或 --expand=天數 \[2.8.90\]**: 僅限 ical-get/ical-post。請參閱[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)。<br />
  展開 RRULE 定義的重複事件，每次「發生」各回傳一筆。若指定天數，該值為省略 --to 時的期間長度（預設 30 天）。
- **--file=檔案名稱**: 指定取得資料的儲存名稱。儲存於 \[執行的 ghost 資料夾\]/ghost/master/var/檔案名稱。
- **--from=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的開始日期。省略時為當日。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的下限（從當日 0 時起）。省略時無下限。
- **--header=SomeHeader: 請求標頭的內容 \[2.6.40\]**: 設定任意名稱的請求標頭。分隔名稱與內容的冒號不可省略。<br />
  由於會覆寫 SSP 提供的標頭資訊，使用時請注意指定內容不可互相矛盾。
- **--http3 \[2.9.47\]**: 使用 HTTP/3(QUIC) 連線。不帶值，預設不使用 HTTP/3（使用 HTTP/1.1，或由伺服器選擇 HTTP/2）。此為相容性用途的明確指定，適合 ghost 更新等不太頻繁的通訊。只有 DNS 的 HTTPS 記錄(RFC 9460) 的 alpn 含有 h3 的主機才會使用 QUIC 連線（Windows 11 以後）。若沒有記錄、未宣告 h3、查詢失敗、以 IP 位址指定，或使用 Windows 10 以前的版本，則不嘗試 QUIC，改用 HTTP/2 或 HTTP/1.1 通訊。無法以 QUIC 連線時，只要尚未傳送請求，也會改用 HTTP/2 或 HTTP/1.1 繼續。<br />
- **--http3-only \[2.9.47\]**: 不檢查 DNS 的 HTTPS 記錄，僅使用 HTTP/3(QUIC) 連線。不帶值。沒有 HTTPS 記錄的伺服器、以 IP 位址指定的伺服器，以及 Windows 10 也能使用 HTTP/3。無法以 QUIC 連線時，不會切換至 HTTP/2 或 HTTP/1.1，而是直接失敗。使用 proxy 的設定、`http://`、WebSocket 等無法使用 QUIC 的連線也會失敗。與 `--http3` 同時指定時，以此選項優先。<br />
  若因 UDP 無法通過、QUIC 交握未成功等原因而無法建立 QUIC 連線，僅在傳送請求前，改用 TCP(HTTP/2 或 HTTP/1.1) 繼續取得資料。對該伺服器（主機與連接埠），之後在 SSP 結束前都不再嘗試 HTTP/3。傳送請求後發生的失敗不會切換，而是進行一般重試。<br />
  設定使用 SOCKS 或 proxy、WebSocket、http（無 TLS）時會忽略此選項，不使用 HTTP/3。由於 QUIC 使用 UDP，若防火牆封鎖 UDP，首次連線會等待數秒後才切換至 TCP。
- **--info \[2.9.47\]**: 每次取得資料時通知傳輸資訊（狀態碼、重新導向、所需時間、接收大小等；名稱與 cURL 的 `-w` 變數相同）。不帶值，HTTP 以 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 以 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 以 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、WebSocket 以 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。未指定時不會通知。<br />
  無論成功或失敗都會通知，事件發生於 SSLInfo 類事件之後、Complete 或 Failure 之前。即使在 --async、--sync 指定以 On 開頭的 ID，事件名稱也不會改變。
- **--insecure \[2.7.34\]**: 略過 TLS 憑證驗證。
- **--ipv4 \[2.9.51\]**: 僅使用名稱解析取得的 IPv4 位址連線（與 cURL 的 `-4` 相同）。不帶值。沒有 IPv4 位址時，不會切換至 IPv6，而是直接失敗。優先於 SSP 的設定（IPv4/IPv6 優先順序）。與 `--ipv6` 同時指定時，後寫的選項生效。<br />
  也適用於 HTTP/3（`--http3`、`--http3-only`）連線。設定使用 proxy 時，適用於連至 proxy 的連線（使用 HTTP proxy 時，由 proxy 解析連線目標的名稱）。使用何種位址連線，可由 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) 的 `remote_ip` 得知（指定 `--info` 時）。
- **--ipv6 \[2.9.51\]**: 僅使用名稱解析取得的 IPv6 位址連線（與 cURL 的 `-6` 相同）。不帶值。沒有 IPv6 位址時，不會切換至 IPv4，而是直接失敗。其他行為與 `--ipv4` 相同。
- **--keep-error-body \[2.9.47\]**: 錯誤回應（4xx、5xx 等狀態非 200、202、203 的回應）的本文也會透過與正常時相同的途徑讀入。指定 --file 時存入該檔案，指定 --nofile 時存入記憶體（Reference3）。--sync、--async 的行為相同。<br />
  未指定時，錯誤回應的本文會被讀取並捨棄，不予儲存。自 \[2.9.47\] 起，--async 也不再儲存（此前的 --async 一律會儲存錯誤回應的本文）。使用錯誤回應本文的 ghost 應加上此選項。<br />
  與 --file 一同指定時，錯誤回應的本文會取代該檔案原有的內容。若只想查看本文，建議使用 --nofile。<br />
  轉址（3xx）、驗證（401）、無本文回應（HEAD、204、304）的處理方式不變。無論是否指定此選項，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（狀態碼）與 Reference6（回應標頭）都會有值。不適用於 WebSocket。
- **--limit=筆數 \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的最大筆數。省略時為 200 筆，指定 0 時不設上限。<br />
  只寫 --limit 時，會進入以當日為開始日期的期間模式。若 --from、--to、--expand、--limit 均未指定，則筆數也不設上限（回傳全部）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，僅在指定時依由新到舊的順序限制筆數。省略或指定 0 時不設上限，即使只寫 --limit 也不會篩選期間。
- **--log=檔案名稱**: 將與伺服器的所有通訊內容記錄至日誌。主要用於開發時除錯。
- **--nodescript**: 不顯示連線中及下載狀態。
- **--nofile=參數（字元編碼） \[2.5.77\]**: 不建立暫存檔，直接將取得的資料展開至記憶體，並存入事件的 Reference3。<br />
  參數指定用來解讀取得資料的字元編碼。未指定時視為 UTF-8。<br />
  由於 Reference 不能包含換行，因此換行碼會轉換為位元組值 1。<br />
  可取得的大小上限為 128KB。<br />
  \[2.8.90\] rss-get/rss-post、ical-get/ical-post 需要檔案進行解析，因此會忽略此指定。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，抑制快取的使用。
- **--param=參數**: 指定 get/post/put 的參數。可指定多次。<br />
  multipart/form-data 時：<br />
  　依需要的數量重複指定 --param=欄位名稱=資料 格式。<br />
  　例： --param=message_body=資料<br />
  application/x-www-form-urlencoded 時：<br />
  　重複指定 --param=欄位名稱=資料 格式時，會以 & 串接全部內容後傳送至伺服器。<br />
  　其他情況下，會以換行字元(CRLF)串接全部內容後傳送至伺服器（舊版相容處理）。<br />
  指定其他 content-type 時：<br />
  　定義多個時，會以換行字元(CRLF)串接全部內容後傳送至伺服器。
- **--param-charset=字元編碼**: 指定字元編碼，例如 Shift_JIS、EUC-JP、UTF-8，預設為 UTF-8。
- **--param-input-file=檔案名稱 \[2.6.40\]**: 要傳送無法透過 --param 選項完整指定的大量資料時，指定儲存傳送資料的檔案。<br />
  若指定的不是絕對路徑，則視為相對於 \[執行的 ghost 資料夾\]/ghost/master/ 的路徑。<br />
  請勿同時指定 --param。<br />
  基本上不處理檔案內容，因此字元編碼及編碼等由使用者自行負責處理。<br />
  但僅在 multipart/form-data 時，會讀取第一行並將其解讀為欄位間的分隔符。<br />
  指定的檔案路徑僅限於 SSP 管轄範圍內（SSP.exe 所在位置以下，或指定用來列舉 ghost 等的資料夾以下）。
- **--progress-notify \[2.6.44\]**: 下載處理期間通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 時為 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]），或在事件 ID 以 On 開頭時，通知其後加上 Progress 的事件。<br />
  指定以 On 開頭的 ID 時，會發生 SHIORI Event \[指定的 ID\]Progress，而非上述事件。<br />
  例：--async=OnExample 時為 OnExampleProgress<br />
  下載處理期間會逐一執行事件通知處理，因此下載速度會降低。<br />
  此外，輸出至檔案時，通知事件時會暫時關閉檔案，收到回應後再重新開啟，因此請注意下載速度會進一步降低。
- **--streaming 或 --streaming=種類 \[2.8.14\]**: 指定 HTTP 請求的串流處理。--streaming=sse 為 Server-Sent Events，--streaming=text 為以換行分隔的串流（NDJSON 等）<br />
  不指定種類而使用 --streaming 時，會依伺服器回應的 Content-Type 適當地進行串流處理。<br />
  收到資料時會通知 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件，或在事件 ID 以 On 開頭時，通知如 OnHogehogeStreaming 一般在後方加上 Streaming 的事件。
- **--sync=識別 ID \[2.6.44\]**: 除了會暫停 Sakura Script 的執行並等待處理完成外，行為與指定 --async 相同。
- **--timeout=秒數**: 指定等待回應的時間（※並非下載所需的時間）。最長 300 秒。<br />
  若在指定秒數內沒有回應，會通知 SHIORI 事件「OnExecuteHTTPFailure」，Reference4 中會包含「timeout」。
- **--to=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱[※iCal 篩選選項](bang-execute-ical-post-URL.note.md)及[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的結束日期（包含該日）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的上限（至當日結束為止）。省略時無上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 連線時使用的 Sec-Websocket-Protocol 標頭。未指定時不會傳送此標頭。
