# OnExecuteHTTPInfo

**カテゴリ:** 其他通訊事件

每次使用 `--info` 選項取得時，無論成功或失敗都會發生一次。以與 cURL 的 `-w` 可用變數（如 `%{time_total}`）相同的名稱通知傳輸資訊。

發生 [OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) 時，會緊接其後、在 [OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md) 之前通知。若未嘗試取得，例如已在取得相同 URL 而導致 Reference4 為 `downloading` 的失敗，則不會發生。

即使以 --async・--sync 指定以 On 開頭的 ID，事件名稱也不會被替換，始終以此事件通知。請以 Reference0 和 Reference1 的組合判別是哪次取得。

- **Reference0**: async ID（若無則為空）
- **Reference1**: 取得的 URL
- **Reference2～**: 將由 `キー`、位元組值 1、`値` 依序組成的字串，每筆放入一個 Reference。

Reference2 以後遵循下列規則。

- 鍵必定唯一，不會出現多個相同的鍵。有多個值時使用 `名前_N`（N 從 1 開始），數量則以另一個鍵通知。
- 不保證排列順序。ghost 應以鍵查找值，並忽略未知的鍵。
- 不包含無法取得值的鍵，以及不適用於該次取得的鍵。
- 值不包含位元組值 1 或換行。

## 鍵

名稱與 cURL 的 `-w` 變數一致。cURL 沒有的 `ssl_version`、`content_encoding`、`redirect_url_N` 是採用近似名稱的自訂鍵。

- **response_code**: 最終回應的狀態碼（十進位）。沒有回應時不包含。
- **http_version**: `1.1` 或 `2`。只有透過 HTTP/2 通訊時才會是 `2`。
- **url_effective**: 最後嘗試取得的 URL。追蹤重新導向時為重新導向目的地的 URL。不包含使用者名稱和密碼，也不包含以 `--param` 附加的參數。
- **num_redirects**: 追蹤重新導向的次數。即使為 0 也會包含。連線失敗的重新導向目的地也會計入。
- **redirect_url_N**: 第 N 個重新導向目的地 URL（絕對 URL）。N 從 1 到 `num_redirects`。不包含使用者名稱和密碼。
- **content_type**: 回應的 `Content-Type` 標頭完整值（含參數）。
- **content_encoding**: 實際解碼的 content-coding（如 `gzip`、`br`）。未壓縮時不包含。
- **size_download**: 收到的本文位元組數。經過壓縮時為解碼前的傳輸量。未讀取本文的回應（HEAD、204、304）不包含。
- **speed_download**: `size_download` 除以 `time_total` 所得的每秒位元組數（整數）。
- **remote_ip**: 連線目的地的 IP 位址。透過 HTTP 代理伺服器或 HTTPS 代理伺服器時，為代理伺服器的位址。
- **remote_port**: 連線目的地的連接埠號碼。與 `remote_ip` 相同，透過代理伺服器時為代理伺服器的連接埠。
- **ssl_version**: 協商出的 TLS 版本（如 `TLSv1.3`）。非 TLS 時不包含。
- **time_namelookup**: 從開始取得到名稱解析完成的時間。
- **time_connect**: 從開始取得到 TCP 連線完成的時間。
- **time_appconnect**: 從開始取得到 TLS 交握完成的時間。非 TLS 時不包含。
- **time_starttransfer**: 從開始取得到收到最終回應的第一個位元組的時間。
- **time_total**: 從開始取得到結束的時間。
- **errormsg**: 失敗的補充資訊（如 `connect() Failed.`）。沒有補充資訊時不包含。這與 Failure 事件的 `Reference4` 錯誤名稱不同，文字內容將來可能變更。

## 時間表示方式

以 `time_` 開頭的值以秒為單位，記錄至小數點後 3 位（例：`0.164`）。意義與 cURL 的 `%{time_total}` 等變數相同。不通知比毫秒更細的值。

各值都是從開始取得起的累計時間，而非互不重疊的區間長度。相加結果不一定等於 `time_total`。

- 「開始取得的時點」是開始連線前一刻。
- 追蹤重新導向時，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer` 是最後一次連線並傳送的請求所花的時間。`time_total` 則是整體時間。
- 如重複使用連線等情況，在開始取得前已完成的階段，其值為 0。

**対応:** SSP 2.9.47
