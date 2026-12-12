# OnExecuteHTTPInfo

**カテゴリ:** 其他通訊事件

每次使用 `--info` 選項進行取得時，無論結果成功或失敗，都會發生一次。使用與 cURL 的 `-w` 可用變數（例如 `%{time_total}`）相同的名稱，通知傳輸資訊。

[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) 發生時，會緊接在其後、[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md) 之前通知。若未嘗試取得，例如相同 URL 的取得已在進行中而使 Reference4 為 `downloading` 的失敗情況，則不會發生。

即使以 --async、--sync 指定以 On 開頭的 ID，事件名稱也不會被取代，始終以本事件通知。請依 Reference0 與 Reference1 的組合判別是哪次取得。

- **Reference0**: async ID（若無則為空）
- **Reference1**: 取得的 URL
- **Reference2～**: 每個 Reference 放入一筆依序排列 `鍵`、位元組值 1、`值` 的字串。

Reference2 以後遵循下列規則。

- 鍵一定是唯一的，不會出現多個相同的鍵。有多個值時使用 `名前_N`（N 從 1 開始），數量則以另一個鍵通知。
- 不保證排列順序。ghost 應以鍵查詢值。請忽略未知的鍵。
- 無法取得值的鍵，以及不適用於該次取得的鍵，不會包含在內。
- 值不包含位元組值 1 和換行。

## 鍵

名稱依照 cURL 的 `-w` 變數命名。cURL 沒有的 `ssl_version`、`content_encoding`、`redirect_url_N` 是以相近名稱命名的自訂鍵。

- **response_code**: 最終回應的狀態碼（十進位）。沒有回應時不包含此鍵。
- **http_version**: `1.1`、`2`、`3` 其中之一。使用 HTTP/2 通訊時為 `2`，以 [--http3](../../sakura-script/misc/bang-execute-http-options-URL.note.md) 指定並使用 HTTP/3 通訊時為 `3`。
- **url_effective**: 最後嘗試取得的 URL。跟隨重新導向時為導向目的地的 URL。不包含使用者名稱和密碼，也不包含以 `--param` 加入的參數。
- **num_redirects**: 跟隨重新導向的次數。即使為 0 也會包含。連線失敗的導向目的地也會計入。
- **redirect_url_N**: 第 N 個導向目的地 URL（絕對 URL）。N 從 1 到 `num_redirects`。不包含使用者名稱和密碼。
- **content_type**: 回應的 `Content-Type` 標頭完整值（包含參數）。
- **content_encoding**: 實際解碼的內容編碼（例如 `gzip`、`br`）。未壓縮時不包含此鍵。
- **size_download**: 接收到的本文位元組數。若經過壓縮，則為解碼前的傳輸量。未讀取本文的回應（HEAD、204、304）不包含此鍵。
- **speed_download**: `size_download` 除以 `time_total` 所得的每秒位元組數（整數）。
- **remote_ip**: 連線目的地的 IP 位址。經由 HTTP 代理伺服器或 HTTPS 代理伺服器時，為代理伺服器的位址。
- **remote_port**: 連線目的地的連接埠號碼。與 `remote_ip` 相同，經由代理伺服器時為代理伺服器的連接埠。
- **ssl_version**: 協商後的 TLS 版本（例如 `TLSv1.3`）。未使用 TLS 時不包含此鍵。
- **time_namelookup**: 從開始取得到名稱解析完成的時間。
- **time_connect**: 從開始取得到 TCP 連線完成的時間。
- **time_appconnect**: 從開始取得到 TLS 交握完成的時間。未使用 TLS 時不包含此鍵。
- **time_starttransfer**: 從開始取得到收到最終回應的第一個位元組的時間。
- **time_total**: 從開始取得到結束的時間。
- **errormsg**: 失敗的補充資訊（例如 `connect() Failed.`）。憑證驗證失敗時，末尾會附上原因（例如 `TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`；原因使用 OpenSSL 的訊息文字）。沒有補充資訊時不包含此鍵。這與 Failure 事件的 `Reference4` 錯誤名稱不同，其文字未來可能變更。

## 時間的表示方式

以 `time_` 開頭的值以秒為單位，記至小數點後 3 位（例如：`0.164`）。其意義與 cURL 的 `%{time_total}` 等變數相同。不會通知比毫秒更精細的值。

各值是從開始取得起累計的時間，並非互不重疊的區間長度。相加的結果不一定等於 `time_total`。

- 「開始取得的時間點」是開始連線的前一刻。
- 跟隨重新導向時，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer` 是最後一次連線並傳送的請求所花費的時間。`time_total` 則是整體時間。
- 重複使用連線等情況下，在開始取得前已完成的階段為 0。

**対応:** SSP 2.9.47
