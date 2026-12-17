# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通訊事件

即使取得失敗（HTTP 回應不是 200），由於 SSL/TLS 層級的連線已成功，仍會收到通知。

即使以 --async 或 --sync 指定以 On 開頭的 ID，事件名稱也不會被取代，仍一律以本事件通知。請透過 Reference0 判斷是哪個請求。

\[2.9.47\] 通知最後連線對象的 TLS 資訊。若重新導向後改為非 TLS 連線，則不會通知。在此之前，由於是在取得完畢並關閉連線後才準備通知，因此即使是 https 連線也不會通知。即使連線的憑證驗證失敗，也會通知對方憑證中取得的資訊（Reference3 以後）。此時 Reference2 為 `sslverify`，接著會通知 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（若沒有則為空）
- **Reference1**: 取得的 URL
- **Reference2**: http 回應代碼（發生錯誤時也會通知）。憑證驗證失敗而未能建立 TLS 連線時（\[2.9.47\]），由於沒有回應，因此填入 `sslverify`。原因會填入 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `errormsg`（附加 `--info` 時）
- **Reference3**: 通訊版本。所使用的密碼套件支援的最低 TLS 版本，例如 "TLSv1.2" 或 "TLSv1.3"。這不是實際協商出的版本（協商出的版本可由 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `ssl_version` 得知）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 發行對象 若要確認名稱，可擷取 /O= 後面的字串<br />
  給程式設計師：填入的是經過 OpenSSL 的 X509_NAME_oneline 處理後的結果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期限開始日期時間 年,月,日,時,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期限結束日期時間 年,月,日,時,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 發行者 若要確認名稱，可擷取 /O= 後面的字串<br />
  給程式設計師：填入的是經過 OpenSSL 的 X509_NAME_oneline 處理後的結果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 依序列出憑證鏈的 CommonName（CN），以逗號分隔
- **Reference10 (2.9.50～)**: 憑證序號。以大寫十六進位表示，不含分隔符號<br />
  例：FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: 憑證（DER）的 SHA-256 指紋。64 位大寫十六進位數字
- **Reference12 (2.9.50～)**: 憑證（DER）的 SHA-1 指紋。40 位大寫十六進位數字
- **Reference13 (2.9.50～)**: 憑證的 SCT（Signed Certificate Timestamp，憑證已登錄至 CT 日誌的證明）清單。每筆格式為「日誌 ID\[位元組值1\]時間戳記\[位元組值1\]來源」，各筆之間以位元組值 2 分隔。沒有 SCT 時（例如自我簽署的憑證）為空。
  - 日誌 ID: CT 日誌的識別碼（32 位元組）經 Base64 編碼後的值。與 CT 日誌清單（log_list.json）中的 log_id 格式相同
  - 時間戳記: CT 日誌接受的日期時間。自 UTC 1970 年 1 月 1 日 0 時起算的毫秒數
  - 來源: embedded（嵌入憑證中）、ocsp（包含在 OCSP Stapling 回應中）。未來可能增加其他值

  例：ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[位元組值1\]1796031425359\[位元組值1\]embedded\[位元組值2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[位元組值1\]1796031425924\[位元組值1\]embedded

Reference10～13 用於將憑證與 CT（Certificate Transparency）日誌比對。CT 日誌中通常只登錄預備憑證（precertificate），而非最終憑證。因此，若以 Reference11 或 Reference12 的指紋找不到，可使用 Reference10 的序號和 Reference8 的發行者進行搜尋。

**対応:** SSP
