# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通訊事件

即使取得失敗（HTTP回應不是200），由於在SSL/TLS層級已成功連線，仍會通知。

即使使用--async或--sync指定以On開頭的ID，事件名稱也不會被取代，永遠以本事件通知。應以Reference0判斷是哪個請求。

\[2.9.47\] 通知最後連線對象的TLS資訊。若因重新導向而改用非TLS連線，則不會通知。在此版本之前，由於是在取得結束並關閉連線後才準備通知，即使是https連線也不會通知。即使連線的憑證驗證失敗，也會通知對方的憑證資訊（Reference3以後，僅限取得到的資訊）。此時Reference2為`sslverify`，接著會通知[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（沒有時為空）
- **Reference1**: 取得的URL
- **Reference2**: http回應碼（即使發生錯誤也會通知）。憑證驗證失敗而未建立TLS連線時（\[2.9.47\]），因為沒有回應，所以會填入`sslverify`。原因會填入[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`errormsg`（使用`--info`時）
- **Reference3**: 通訊版本。所使用的密碼套件支援的最低TLS版本，會填入"TLSv1.2"或"TLSv1.3"等值。這不是實際協商後的版本（協商後的版本可透過[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`ssl_version`得知）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 憑證主體 若要確認名稱，可擷取/O=後面的字串<br />
  給程式設計師：填入的是經OpenSSL的X509_NAME_oneline處理後的結果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期限開始日期時間 年,月,日,時,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期限結束日期時間 年,月,日,時,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 發行者 若要確認名稱，可擷取/O=後面的字串<br />
  給程式設計師：填入的是經OpenSSL的X509_NAME_oneline處理後的結果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 依序列出憑證鏈的CommonName(CN)，以逗號分隔

**対応:** SSP
