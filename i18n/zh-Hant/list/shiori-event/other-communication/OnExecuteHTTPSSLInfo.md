# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通訊事件

即使取得失敗（HTTP 回應不是 200），由於 SSL/TLS 層級的連線成功，仍會收到通知。

即使以 --async・--sync 指定以 On 開頭的 ID，事件名稱也不會被取代，始終以本事件通知。請透過 Reference0 判斷屬於哪個請求。

\[2.9.47\] 通知最後連線對象的 TLS 資訊。若重新導向後改為非 TLS 連線，則不會通知。在此之前，由於是在取得完成並關閉連線後才準備通知，因此即使是 https 連線也不會通知。即使連線的憑證驗證失敗，也會通知對方憑證中取得的資訊（Reference3 以後）。此時 Reference2 為 `sslverify`，接著會通知 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（若沒有則為空）
- **Reference1**: 取得的 URL
- **Reference2**: http 回應代碼（即使發生錯誤也會通知）。憑證驗證失敗而未能建立 TLS 連線時（\[2.9.47\]），由於沒有回應，因此填入 `sslverify`。原因填入 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `errormsg`（指定 `--info` 時）
- **Reference3**: 通訊版本。這是所使用的加密套件支援的最低 TLS 版本，填入 "TLSv1.2" 或 "TLSv1.3" 等值，並非實際交涉出的版本（交涉出的版本可從 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `ssl_version` 得知）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 核發對象。若要確認名稱，可擷取 /O= 之後的字串<br />
  給程式設計師：填入經過 OpenSSL 的 X509_NAME_oneline 處理後的結果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期限開始日期時間，年,月,日,時,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期限結束日期時間，年,月,日,時,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 核發者。若要確認名稱，可擷取 /O= 之後的字串<br />
  給程式設計師：填入經過 OpenSSL 的 X509_NAME_oneline 處理後的結果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 依序列出憑證鏈的 CommonName（CN），以逗號分隔
- **Reference10 (2.9.50～)**: 憑證的序號。使用大寫十六進位數字，不含分隔符號<br />
  例：FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: 憑證（DER）的 SHA-256 指紋。64 位大寫十六進位數字
- **Reference12 (2.9.50～)**: 憑證（DER）的 SHA-1 指紋。40 位大寫十六進位數字
- **Reference13 (2.9.50～)**: 憑證的 SCT（Signed Certificate Timestamp，憑證已登錄至 CT 日誌的證據）清單。每筆格式為「日誌 ID\[位元組值1\]時間戳記\[位元組值1\]來源」，各筆之間以位元組值 2 分隔。沒有 SCT 時（例如自簽憑證）為空。
  - 日誌 ID: CT 日誌識別碼（32 位元組）的 Base64 編碼，與 CT 日誌清單（log_list.json）中的 log_id 格式相同
  - 時間戳記: CT 日誌接受的日期時間，以 UTC 1970 年 1 月 1 日 0 時起算的毫秒數表示
  - 來源: embedded（嵌入憑證中）、ocsp（包含於 OCSP 裝訂回應中）。未來可能增加其他值

  例：ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[位元組值1\]1796031425359\[位元組值1\]embedded\[位元組值2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[位元組值1\]1796031425924\[位元組值1\]embedded

Reference10～13 用於將憑證與 CT（Certificate Transparency）日誌比對。CT 日誌中登錄的往往只有預先憑證（precertificate），而非最終憑證。因此，若使用 Reference11 或 Reference12 的指紋搜尋不到，可使用 Reference10 的序號和 Reference8 的核發者搜尋。

- **Reference14 (2.9.51～)**: Windows 確認的憑證撤銷狀態。填入 Windows 取得 CRL 或 OCSP 後確認憑證鏈中憑證（根憑證除外）的結果。未確認時（Windows 7 以前的版本、首次以 `--insecure` 連線時等）為空。確認結果會針對每張憑證保留 1 小時，因此即使是恢復工作階段的連線或指定 `--insecure` 的連線，在這段期間內也會填入已確認的結果。
  - good: 未撤銷
  - revoked: 已撤銷
  - distrusted: 明確不受信任，例如列於 Windows 的「不受信任的憑證」中
  - unknown: 因離線或逾時而無法確認撤銷狀態
- **Reference15 (2.9.51～)**: OCSP 裝訂（伺服器在 TLS 交握時一併傳送的撤銷狀態證明）的內容。伺服器未傳送時（許多伺服器不會傳送）以及指定 `--insecure` 時為空。
  - good: 未撤銷
  - revoked: 已撤銷
  - unknown: 回應者（OCSP 回應伺服器）不知道這張憑證
  - invalid: 回應無法使用（無法驗證簽章、沒有針對此憑證的回應、超出有效期限等）
- **Reference16 (2.9.51～)**: Reference15 為 revoked 時的撤銷日期時間，年,月,日,時,分,秒。其他情況為空
- **Reference17 (2.9.51～)**: Reference15 為 revoked 時的撤銷原因。填入 keyCompromise（私密金鑰洩漏）、superseded（已取代）、cessationOfOperation（停止營運）等 RFC 5280 的 CRLReason 名稱。回應中沒有原因時及其他情況為空
- **Reference18 (2.9.51～)**: OCSP 裝訂回應的建立日期時間（thisUpdate），年,月,日,時,分,秒。Reference15 為空時為空
- **Reference19 (2.9.51～)**: OCSP 裝訂回應的有效期限（nextUpdate），年,月,日,時,分,秒。回應中沒有此欄位或 Reference15 為空時為空

憑證已撤銷的網站會因憑證驗證失敗而無法連線。此時 Reference2 為 `sslverify`，Reference14 或 Reference15 會填入 revoked。Reference14 和 Reference15 都為空時，表示無法確認，而非未撤銷。

**対応:** SSP
