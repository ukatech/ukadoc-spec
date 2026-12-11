# OnExecuteHTTPInfo

**カテゴリ:** 其他通訊事件

每次使用`--info`選項進行取得時，無論結果成功或失敗，都會發生一次。以與cURL的`-w`可用變數（如`%{time_total}`）相同的名稱通知傳輸資訊。

當[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md)發生時，會在其後立即通知，並在[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)之前通知。若未嘗試取得則不會發生，例如因相同URL的取得作業已在進行中，導致Reference4為`downloading`的失敗。

即使使用--async或--sync指定以On開頭的ID，事件名稱也不會被取代，永遠以本事件通知。應以Reference0和Reference1的組合判斷是哪一次取得。

- **Reference0**: async ID（沒有時為空）
- **Reference1**: 取得的URL
- **Reference2～**: 將依序排列`鍵`、位元組值1、`值`的字串，每筆各放入一個Reference。

Reference2以後遵循下列規則。

- 鍵必定唯一，不會出現多個相同的鍵。具有多個值時使用`名前_N`（N從1開始），數量則以另一個鍵通知。
- 不保證排列順序。ghost應以鍵查找值，並忽略未知的鍵。
- 無法取得值的鍵，以及不適用於該次取得的鍵不會包含在內。
- 值不包含位元組值1及換行。

## 鍵

名稱與cURL的`-w`變數一致。cURL沒有的`ssl_version`、`content_encoding`、`redirect_url_N`是以近似名稱命名的自訂鍵。

- **response_code**: 最終回應的狀態碼（十進位）。沒有回應時不包含此鍵。
- **http_version**: `1.1`或`2`。只有使用HTTP/2通訊時才會是`2`。
- **url_effective**: 最後嘗試取得的URL。追蹤重新導向時為導向目標的URL。不包含使用者名稱和密碼，也不包含以`--param`附加的參數。
- **num_redirects**: 追蹤重新導向的次數。即使為0也會包含此鍵。連線失敗的導向目標也會計入。
- **redirect_url_N**: 第N個導向目標URL（絕對URL）。N從1到`num_redirects`。不包含使用者名稱和密碼。
- **content_type**: 回應的`Content-Type`標頭完整值（包含參數）。
- **content_encoding**: 實際解碼的content-coding（如`gzip`、`br`）。未壓縮時不包含此鍵。
- **size_download**: 接收的本文位元組數。經過壓縮時為解碼前的傳輸量。未讀取本文的回應（HEAD、204、304）不包含此鍵。
- **speed_download**: 將`size_download`除以`time_total`所得的每秒位元組數（整數）。
- **remote_ip**: 連線目標的IP位址。透過HTTP代理伺服器或HTTPS代理伺服器時，為代理伺服器的位址。
- **remote_port**: 連線目標的連接埠號碼。與`remote_ip`相同，透過代理伺服器時為代理伺服器的連接埠。
- **ssl_version**: 協商後的TLS版本（如`TLSv1.3`）。非TLS時不包含此鍵。
- **time_namelookup**: 從開始取得到名稱解析完成的時間。
- **time_connect**: 從開始取得到TCP連線完成的時間。
- **time_appconnect**: 從開始取得到TLS交握完成的時間。非TLS時不包含此鍵。
- **time_starttransfer**: 從開始取得到收到最終回應的第一個位元組的時間。
- **time_total**: 從開始取得到結束的時間。
- **errormsg**: 失敗的補充資訊（如`connect() Failed.`）。憑證驗證失敗時，末尾會附上原因（如`TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`；原因使用OpenSSL的原文）。沒有補充資訊時不包含此鍵。這與Failure事件的`Reference4`錯誤名稱不同，文字內容將來可能變更。

## 時間的表示方式

以`time_`開頭的值以秒為單位，記至小數點後3位（例：`0.164`）。意義與cURL的`%{time_total}`等變數相同。不會通知比毫秒更精細的值。

各值是從開始取得起累計的時間，並非互不重疊的區間長度。相加結果不一定等於`time_total`。

- 「開始取得的時間點」是開始連線之前。
- 追蹤重新導向時，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer`是最後一次連線並傳送的請求所花費的時間。`time_total`則是整體時間。
- 例如重複使用連線時，在開始取得前已完成的階段其值為0。

**対応:** SSP 2.9.47
