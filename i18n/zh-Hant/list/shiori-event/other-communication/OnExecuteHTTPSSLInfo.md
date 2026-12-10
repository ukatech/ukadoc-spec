# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通訊事件

即使擷取失敗（HTTP 回應不是 200），由於 SSL/TLS 層級的連線已成功，仍會發出通知。

即使透過 --async 或 --sync 指定以 On 開頭的 ID，事件名稱也不會被取代，始終以本事件通知。請透過 Reference0 判斷屬於哪個請求。

\[2.9.47\] 通知最後連線對象的 TLS 資訊。若因重新導向而改為非 TLS 連線，則不會通知。在此版本之前，由於是在擷取完成並關閉連線後才準備通知，因此即使是 https 連線也不會通知。

- **Reference0**: async ID（若無則為空）
- **Reference1**: 擷取 URL
- **Reference2**: http 回應代碼（即使發生錯誤也會通知）
- **Reference3**: 通訊版本。這是所使用的加密套件可用的最低 TLS 版本，例如 "TLSv1.2" 或 "TLSv1.3"。這不是實際協商的版本（協商的版本可透過 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `ssl_version` 得知）。
- **Reference4**: 加密方式<br />
  例如：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 憑證主體。若要確認名稱，可擷取 /O= 之後的字串<br />
  給程式設計師：此值為傳入 OpenSSL 的 X509_NAME_oneline 後的結果<br />
  例如：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期限起始日期時間：年,月,日,時,分,秒<br />
  例如：2011,7,7,9,0,0
- **Reference7**: 有效期限結束日期時間：年,月,日,時,分,秒<br />
  例如：2012,7,28,8,59,59
- **Reference8**: 簽發者。若要確認名稱，可擷取 /O= 之後的字串<br />
  給程式設計師：此值為傳入 OpenSSL 的 X509_NAME_oneline 後的結果<br />
  例如：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 依序列出憑證鏈中的 CommonName(CN)，以逗號分隔

**対応:** SSP
