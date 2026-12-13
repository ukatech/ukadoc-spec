# OnExecuteHTTPInfo

**カテゴリ:** 其他通訊事件

每次使用`--info`選項進行擷取時，無論結果成功或失敗，都會發生一次。以與cURL的`-w`可用變數（例如`%{time_total}`）相同的名稱通知傳輸資訊。

[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md)發生時，會緊接其後、在[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)之前通知。若未嘗試擷取，則不會發生，例如相同URL的擷取已在進行中，導致Reference4為`downloading`的失敗。

即使用--async或--sync指定以On開頭的ID，事件名稱也不會被取代，一律以此事件通知。請以Reference0和Reference1的組合判斷屬於哪次擷取。

- **Reference0**: async ID（若無則為空）
- **Reference1**: 擷取URL
- **Reference2～**: 將依序排列`鍵`、位元組值1、`值`的字串，每筆放入一個Reference。

Reference2以後遵循下列規則。

- 鍵一定是唯一的，同一個鍵不會出現多次。若有多個值，則使用`名前_N`（N從1開始），數量以另一個鍵通知。
- 不保證排列順序。ghost應以鍵查找值，並忽略不認識的鍵。
- 無法取得值的鍵，以及不適用於該次擷取的鍵不會包含在內。
- 值不包含位元組值1和換行字元。

## 鍵

名稱與cURL的`-w`變數一致。cURL沒有的`ssl_version`、`content_encoding`、`redirect_url_N`是以相近名稱命名的自訂鍵。

- **response_code**: 最終回應的狀態碼（十進位）。若無回應則不包含。
- **http_version**: `1.1`、`2`、`3`其中之一。透過HTTP/2通訊時為`2`，以[--http3 / --http3-only](../../sakura-script/misc/bang-execute-http-options-URL.note.md)指定並透過HTTP/3通訊時為`3`。
- **url_effective**: 最後嘗試擷取的URL。追蹤重新導向時，為重新導向的目標URL。不包含使用者名稱和密碼，也不包含以`--param`附加的參數。
- **num_redirects**: 追蹤重新導向的次數。為0時也會包含，連線失敗的重新導向目標也會計入。
- **redirect_url_N**: 第N個重新導向目標URL（絕對URL）。N從1到`num_redirects`。不包含使用者名稱和密碼。
- **content_type**: 回應的`Content-Type`標頭完整值（含參數）。
- **content_encoding**: 實際解碼的content-coding（例如`gzip`、`br`）。若未壓縮則不包含。
- **size_download**: 收到的本文位元組數。若經過壓縮，則為解碼前的傳輸量。未讀取本文的回應（HEAD、204、304）不包含此值。
- **speed_download**: `size_download`除以`time_total`所得的每秒位元組數（整數）。
- **remote_ip**: 連線目標的IP位址。透過HTTP代理伺服器或HTTPS代理伺服器時，為代理伺服器的位址。
- **remote_port**: 連線目標的連接埠號碼。與`remote_ip`相同，透過代理伺服器時為代理伺服器的連接埠。
- **ssl_version**: 協商出的TLS版本（例如`TLSv1.3`）。若未使用TLS則不包含。
- **time_namelookup**: 從開始擷取到名稱解析完成的時間。
- **time_connect**: 從開始擷取到TCP連線完成的時間。
- **time_appconnect**: 從開始擷取到TLS交握完成的時間。若未使用TLS則不包含。
- **time_starttransfer**: 從開始擷取到收到最終回應的第一個位元組的時間。
- **time_total**: 從開始擷取到結束的時間。
- **errormsg**: 失敗的補充資訊（例如`connect() Failed.`）。憑證驗證失敗時，末尾會附加原因（例如`TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`，原因使用OpenSSL的訊息文字）。若無補充資訊則不包含。此值與Failure事件的`Reference4`錯誤名稱不同，文字內容未來可能變更。

## 時間的表示方式

以`time_`開頭的值以秒為單位，寫至小數點後3位（例：`0.164`）。其意義與cURL的`%{time_total}`等變數相同。不會通知比毫秒更精細的數值。

各值都是從開始擷取起的累計時間，而非互不重疊的區間長度。相加結果不一定等於`time_total`。

- 「開始擷取的時間點」是開始連線的前一刻。
- 追蹤重新導向時，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer`是最後一次連線並傳送的請求所對應的時間。`time_total`則是整體時間。
- 例如重複使用連線時，在開始擷取前已完成的階段其值為0。

**対応:** SSP 2.9.47
