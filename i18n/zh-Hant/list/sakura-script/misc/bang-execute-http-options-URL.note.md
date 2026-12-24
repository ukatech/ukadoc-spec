# http/rss/ical/websocket 選項

全部都可省略。若未指定 `--async=` 或 `--sync=`，除 WebSocket 外，指令碼會暫停執行直到處理結束，識別 ID 則為空。

- **--accept=Accept 請求標頭的內容 \[2.7.34\]**: 指定 Accept 標頭，用以指定可接收的 Content-Type 格式。
- **--accept-language=Accept-Language 請求標頭的內容 \[2.7.34\]**: 指定 Accept-Language 標頭，以控制國際化相關行為。
- **--async=識別 ID**: 不等待處理完成，繼續執行 Sakura Script，並在處理完成後通知事件。<br />
  HTTP 的事件為 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 的事件為 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 的事件為 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  whois-get 的事件為 [OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md) 或 [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)，rdap-get 的事件為 [OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md) 或 [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)。 \[2.9.53\]<br />
  WebSocket 會在連線、接收、斷線等時機發生 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) 事件（由於永遠以非同步方式運作，無法套用 --sync）。<br />
  指定不以 On 開頭的 ID 時，會發生上述名稱的事件。<br />
  指定以 On 開頭的 ID 時，HTTP/RSS/iCal/whois/rdap 會發生 \[指定的 ID\]（成功）/\[指定的 ID\]Failure（失敗）事件。WebSocket 會發生 \[指定的 ID\]Open/\[指定的 ID\]（接收）/\[指定的 ID\]Reconnect/\[指定的 ID\]Close/\[指定的 ID\]Failure 事件。<br />
  例如：--async=OnExample 時，HTTP/RSS/iCal/whois/rdap→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 系列事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteRDAP_SSLInfo](../../shiori-event/other-communication/OnExecuteRDAP_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不受此規則影響，即使指定以 On 開頭的 ID，也一律以上述事件名稱通知。<br />
  若要暫停 Sakura Script 的執行，請改用 --sync（不適用於 WebSocket）。
- **--authorization=Authorization 請求標頭的內容 \[2.6.37\]**: 在 OAuth 等必須使用 Authorization 標頭的情況下預先設定。
- **--cookie=Cookie 資料**: 指定 Cookie 資料，必要時可直接指定 OnExecuteHTTPComplete 的 Reference5 值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定)**: 僅限 http-post。指定以何種格式傳送 param 指定的參數。<br />
  未指定時為 application/x-www-form-urlencoded。<br />
  請注意，視指定格式而定，param 的寫法可能受限。<br />
  從 \[2.6.37\] 起，此資訊會直接反映在 Content-Type 請求標頭中。
- **--expand 或 --expand=天數 \[2.8.90\]**: 僅限 ical-get/ical-post。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)。<br />
  展開 RRULE 的重複規則，每次「發生」各回傳一筆。若指定天數，則作為省略 --to 時的期間長度（預設為 30 天）。
- **--file=檔案名稱**: 指定所取得資料的儲存名稱。會儲存至 \[執行的 ghost 資料夾\]/ghost/master/var/檔案名稱。<br />
  省略時，使用 URL 中最後一個 `/` 之後的部分作為儲存名稱（不含 `?` 或 `#` 之後的部分）。若該部分為空，則使用 `index.html`。rss/ical 會使用暫存檔，不會留在 var 資料夾中。
- **--from=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)、[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的起始日。省略時為當日。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的下限（從該日 0 時起）。省略時無下限。
- **--header=SomeHeader: 請求標頭的內容 \[2.6.40\]**: 設定任意名稱的請求標頭。名稱與內容之間的冒號不可省略。<br />
  由於會覆寫 SSP 提供的標頭資訊，使用時請注意指定的內容不能互相矛盾。
- **--http3 \[2.9.47\]**: 使用 HTTP/3(QUIC) 連線。不接受值，預設不使用 HTTP/3（使用 HTTP/1.1，或由伺服器選擇 HTTP/2）。這是為相容性而提供的明確指定，適合 ghost 更新等不太頻繁的通訊。僅對 DNS 的 HTTPS 紀錄(RFC 9460) 的 alpn 包含 h3 的主機使用 QUIC 連線（Windows 11 以上）。若沒有紀錄、未宣告 h3、查詢失敗、以 IP 位址指定，或使用 Windows 10 以前的版本，則不嘗試 QUIC，改以 HTTP/2 或 HTTP/1.1 通訊。即使無法以 QUIC 連線，只要尚未傳送請求，也會改用 HTTP/2 或 HTTP/1.1 繼續。<br />
- **--http3-only \[2.9.47\]**: 不檢查 DNS 的 HTTPS 紀錄，僅使用 HTTP/3(QUIC) 連線。不接受值。沒有 HTTPS 紀錄的伺服器、以 IP 位址指定的伺服器，以及 Windows 10 也可使用 HTTP/3。無法以 QUIC 連線時，不會切換至 HTTP/2 或 HTTP/1.1，而是直接失敗。設定使用代理伺服器、`http://`、WebSocket 等無法使用 QUIC 的連線也會失敗。與 `--http3` 同時指定時，此選項優先。<br />
  因 UDP 無法通過、QUIC 交握未能完成等原因而無法建立 QUIC 連線時，僅在尚未傳送請求的情況下，改用 TCP(HTTP/2 或 HTTP/1.1) 繼續取得資料。此後在結束 SSP 之前，不會再對該伺服器（主機與連接埠）嘗試 HTTP/3。若在傳送請求後失敗，則不會切換，而是進行一般重試。<br />
  設定使用 SOCKS 或代理伺服器時，以及使用 WebSocket、http（無 TLS）時，此選項會被忽略，不會使用 HTTP/3。由於 QUIC 使用 UDP，若防火牆封鎖 UDP，首次連線會等待數秒後才切換至 TCP。
- **--info \[2.9.47\]**: 每次取得資料時，通知傳輸資訊（狀態碼、重新導向、所需時間、接收大小等，名稱與 cURL 的 `-w` 變數相同）。不接受值，HTTP 以 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 以 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 以 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、rdap-get 以 [OnExecuteRDAP_Info](../../shiori-event/other-communication/OnExecuteRDAP_Info.md) \[2.9.53\]、WebSocket 以 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。未指定時不會通知。<br />
  成功或失敗時都會通知，在 SSLInfo 系列事件之後、Complete 或 Failure 之前發生。即使使用 --async、--sync 指定以 On 開頭的 ID，事件名稱也不會改變。
- **--insecure \[2.7.34\]**: 略過 TLS 憑證驗證。
- **--ipv4 \[2.9.51\]**: 僅使用名稱解析取得的 IPv4 位址連線（與 cURL 的 `-4` 相同）。不接受值。若沒有 IPv4 位址，不會切換至 IPv6，而是直接失敗。優先於 SSP 的設定（IPv4/IPv6 優先順序）。與 `--ipv6` 同時指定時，以後指定者生效。<br />
  也適用於 HTTP/3（`--http3`、`--http3-only`）連線。設定使用代理伺服器時，適用於與代理伺服器的連線（使用 HTTP 代理伺服器時，連線目標的名稱由代理伺服器解析）。指定 `--info` 時，可透過 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) 的 `remote_ip` 得知使用哪種位址連線。
- **--ipv6 \[2.9.51\]**: 僅使用名稱解析取得的 IPv6 位址連線（與 cURL 的 `-6` 相同）。不接受值。若沒有 IPv6 位址，不會切換至 IPv4，而是直接失敗。其他行為與 `--ipv4` 相同。
- **--keep-error-body \[2.9.47\]**: 錯誤回應（4xx、5xx 等狀態碼非 200、202、203 的回應）的本文也會透過與正常情況相同的途徑取得。若指定 --file，則存入該檔案；若指定 --nofile，則存入記憶體（Reference3）。--sync 與 --async 的行為相同。<br />
  未指定時，錯誤回應的本文會讀取後捨棄，不會儲存。從 \[2.9.47\] 起，--async 也不再儲存（此前的 --async 一律會儲存錯誤回應的本文）。使用錯誤回應本文的 ghost 應加上此選項。<br />
  與 --file 一起指定時，錯誤回應的本文會取代該檔案原有的內容。若只想查看本文，可使用 --nofile。<br />
  重新導向（3xx）、驗證（401）、無本文的回應（HEAD、204、304）的處理方式不變。無論是否指定此選項，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（狀態碼）與 Reference6（回應標頭）都會有值。不適用於 WebSocket。
- **--limit=筆數 \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)、[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件的最大筆數。省略時為 200 筆，指定 0 則不限制。<br />
  若只指定 --limit，會進入以當日為起始日的期間模式。若 --from、--to、--expand、--limit 皆未指定，則筆數也無上限（回傳全部）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，僅在指定時依由新到舊的順序截取指定筆數。省略或指定 0 時不限制，且即使只指定 --limit，也不會篩選期間。
- **--log=檔案名稱**: 將與伺服器通訊的所有內容記錄至日誌。主要供開發時除錯使用。
- **--nodescript**: 不顯示線上狀態與下載進度。
- **--nofile=參數（字元編碼） \[2.5.77\]**: 不建立暫存檔，而是在記憶體中展開取得的資料，並存入事件的 Reference3。<br />
  參數指定應用於解讀所取得資料的字元編碼。未指定時視為 UTF-8。<br />
  由於 Reference 不能包含換行，換行碼會轉換為位元組值 1。<br />
  可取得的大小上限為 128KB。<br />
  \[2.8.90\] rss-get/rss-post、ical-get/ical-post 需要用於解析的檔案，因此會忽略此指定。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，以抑制快取的使用。
- **--param=參數**: 指定 get/post/put 的參數。可多次指定。<br />
  multipart/form-data 時：<br />
  　依需要的數量重複指定 --param=欄位名稱=資料 格式。<br />
  　例如： --param=message_body=資料<br />
  application/x-www-form-urlencoded 時：<br />
  　重複指定 --param=欄位名稱=資料 格式時，會以 & 串接全部內容並傳送至伺服器。<br />
  　其他情況則以換行字元(CRLF) 串接全部內容並傳送至伺服器（向下相容處理）。<br />
  指定其他 content-type 時：<br />
  　若定義多個，會以換行字元(CRLF) 串接全部內容並傳送至伺服器。
- **--param-charset=字元編碼**: 指定字元編碼，例如 Shift_JIS、EUC-JP、UTF-8，預設為 UTF-8。
- **--param-input-file=檔案名稱 \[2.6.40\]**: 若要傳送無法以 --param 選項完整指定的大量資料，可指定存放傳送資料的檔案。<br />
  若指定的不是絕對路徑，則會解讀為相對於 \[執行的 ghost 資料夾\]/ghost/master/ 的路徑。<br />
  請勿同時指定 --param。<br />
  基本上不會處理檔案內容，因此字元編碼及編碼等事宜應由使用端自行負責。<br />
  但僅在 multipart/form-data 時，會讀取第一行並將其解讀為欄位間的分隔符。<br />
  指定的檔案路徑僅限 SSP 管轄範圍內（SSP.exe 所在位置及其下層，或指定用來列舉 ghost 等項目的資料夾及其下層）。
- **--progress-notify \[2.6.44\]**: 下載處理期間通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 時為 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]），若事件 ID 以 On 開頭，則通知在其後加上 Progress 的事件。<br />
  指定以 On 開頭的 ID 時，會改為發生 SHIORI Event \[指定的 ID\]Progress。<br />
  例如：--async=OnExample 時為 OnExampleProgress<br />
  由於下載處理期間會逐一進行事件通知處理，下載速度會降低。<br />
  此外，輸出至檔案時，通知事件時會暫時關閉檔案，收到回應後再重新開啟，請注意這會進一步降低下載速度。
- **--server=伺服器 \[2.9.53\]**: 僅限 whois-get/rdap-get。指定查詢對象。<br />
  [whois-get](bang-execute-whois-get-query.md) 中為 whois 伺服器的主機名稱或 IP 位址（`whois.example.net`、`whois.example.net:4343`、`[2001:db8::1]:43`）。只查詢指定的伺服器，不追蹤回應中的參照對象。省略時從 IANA 開始追蹤。<br />
  [rdap-get](bang-execute-rdap-get-query.md) 中為 RDAP 的基底 URL（`https://rdap.example.net/`）或主機名稱（若無配置則為 https）。省略時從 IANA 的 bootstrap 選取。
- **--streaming 或 --streaming=種類 \[2.8.14\]**: 指定 HTTP 請求的串流處理。--streaming=sse 為 Server-Sent Events，--streaming=text 為以換行分隔的串流（例如 NDJSON）。<br />
  若未指定種類而使用 --streaming，會依伺服器回應的 Content-Type 適當處理串流。<br />
  收到的資料會透過 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件通知；若事件 ID 以 On 開頭，則通知如 OnHogehogeStreaming 般在其後加上 Streaming 的事件。
- **--sync=識別 ID \[2.6.44\]**: 除了會暫停執行 Sakura Script 並等待處理完成外，行為與指定 --async 相同。
- **--timeout=秒數**: 指定等待回應的時間（※並非下載所需時間）。最多 300 秒。省略時為 10 秒（WebSocket 為 30 秒）。<br />
  若在指定秒數內未收到回應，會通知 SHIORI 事件「OnExecuteHTTPFailure」，且 Reference4 的值為「timeout」。<br />
  whois-get \[2.9.53\] 中，此值為連線及每次接收時的等待時間（省略時為 15 秒）。
- **--to=yyyymmdd \[2.8.90\]**: 僅限 ical-get/ical-post、rss-get/rss-post \[2.8.92\]。請參閱 [※iCal 篩選選項](bang-execute-ical-post-URL.note.md)、[※RSS 篩選選項](bang-execute-rss-post-URL.note.md)。<br />
  回傳事件期間的結束日（包含該日）。<br />
  \[2.8.92\] 在 rss-get/rss-post 中，為回傳項目更新日期時間的上限（至該日結束為止）。省略時無上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 連線時使用的 Sec-Websocket-Protocol 標頭。未指定時，不會傳送此標頭。
