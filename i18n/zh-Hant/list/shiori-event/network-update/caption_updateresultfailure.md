# 網路失敗原因

- **timeout**: 逾時。
- **too slow**: *SSP會回傳timeout，因此不會出現*。網路連線非常緩慢。
- **md5 miss**: MD5不符。
- **artificial**: 使用者操作中斷更新。
- **404 等**: 以該狀態碼表示的失敗。
- **fileio**: ※僅SSP。因空間不足而無法寫入更新目標。
- **readonly**: ※僅SSP。因唯讀旗標而無法寫入更新目標。檔案或資料夾設有唯讀旗標時會發生。
- **virusdetect**: ※僅SSP。可能在資料中偵測到病毒。 \[2.5.15\]
- **toomanyredirect**: ※僅SSP。因重新導向次數過多而中止處理。 \[2.5.15\]
- **executing**: ※僅SSP。因已在執行更新，阻止重複啟動。 \[2.5.26\]
- **parse**: ※僅SSP。雖然取得成功，但解析內容失敗。發生於rss-get/rss-post、ical-get/ical-post。rdap-get則在無法讀取用於選擇查詢對象的bootstrap時發生。 \[2.9.53\]
- **downloading**: ※僅SSP。因相同URL的取得作業已在進行，阻止重複取得。發生於execute-http/rss/ical。 \[2.8.90\] whois-get/rdap-get則在相同查詢已在進行時發生。 \[2.9.53\]
- **paramerror**: ※僅SSP。因執行更新標籤的設定錯誤而無法執行更新。 \[2.5.26\] whois-get/rdap-get則在查詢或`--server=`的指定不正確時發生（未送出查詢）。 \[2.9.53\]
- **noserver**: ※僅SSP。rdap-get中，IANA的bootstrap未列出接受該查詢的RDAP伺服器。 \[2.9.53\]
