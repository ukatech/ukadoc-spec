# response

## 範例

```
SHIORI/3.0 200 OK
Charset: UTF-8
Sender: AYA
Value: \1\s[10]\0\s[0]\e
```

※換行碼為 CR+LF。<br />
※結尾必須以空行（與前一行的結尾合計為 (CR+LF)x2）結束。

- **狀態碼**：與 HTTP 相同，200 系列表示成功，其他表示某種失敗（錯誤）。<br />
  目前主要使用的狀態碼如下。

  - **200**：200 OK<br />
    成功，有回傳值（Value）。
  - **204**：204 No Content<br />
    成功，無回傳值。
  - **311**：311 Not Enough<br />
    在 ID: OnTeach（SHIORI/2 系列的 TEACH 方法）中，表示需要更多資訊。<br />
    再次開啟輸入框詢問使用者，輸入完成後新增包含輸入字串的 Reference。
  - **312**：312 Advice<br />
    在 ID: OnTeach（SHIORI/2 系列的 TEACH 方法）中，表示最近輸入的字串無法解析，應予以捨棄。<br />
    捨棄最後一個 Reference，再次開啟輸入框詢問使用者，輸入完成後新增包含輸入字串的 Reference。
  - **400**：400 Bad Request<br />
    無法解析請求字串。
  - **500**：500 Internal Server Error<br />
    SHIORI 內部發生某種錯誤，無法回傳回應。

- **Charset**：字元編碼。建議放在第一行，或至少放在字元編碼超出 ASCII 範圍的行之前。

- **Sender**：傳送者。通常是 SHIORI 的名稱。

- **Value**：要說話的腳本。

- **ValueNotify \[SSP 擴充 2.5.35\]**：*\[實驗性功能\]*<br />
  即使請求方法為 NOTIFY，也能執行 Sakura Script 的擴充功能。<br />
  此標頭回傳的 Sakura Script 會立即執行。若為 GET，則會在執行 Value 標頭中的腳本之前執行。<br />
  可執行的標籤極為有限，所有其他標籤及字串都會被忽略。<br />
  <del>方法不是 NOTIFY 或已有 Value 標頭時會被忽略。</del> 2.6.76 起廢除此限制<br />
  目前可執行的標籤如下：

  - `\![sound]`
  - `\![set,trayicon]`
  - `\![set,trayballoon]`
  - `\![raise]`
  - `\![raiseother]`
  - `\![raiseplugin]`
  - `\![timerraiseother]`
  - `\![timerraiseplugin]`
  - `\![notify]`
  - `\![notifyother]`
  - `\![notifyplugin]`
  - `\![get,property]` ＋2.6.82
  - `\![set,property]` ＋2.6.82
  - `\![gamepad,keyassign]` ＋2.9.45
  - `\![gamepad,keyunassign]` ＋2.9.45
  - `\![gamepad,keyclear]` ＋2.9.45

- **SecurityLevel \[SSP 擴充\]**：以下其中一種。

  - **local**：相當於來自執行中裝置內部的腳本之安全層級。
  - **external**：相當於來自執行中裝置外部的腳本之安全層級。

  要說話的腳本之 SecurityLevel。若為 external，部分腳本會因安全功能而無法執行。

- **Marker \[SSP 擴充\]**：要顯示在 balloon 標記（balloon 下方的附加資訊）中的字串。

- **ErrorLevel \[SSP 擴充\]**：SHIORI 內部發生的錯誤層級。為以下其中一種。要表示多個錯誤時，以位元組值 1 分隔。

  - **info**：資訊。不是錯誤。
  - **notice**：通知。例如雖稱不上錯誤但應修正的寫法。
  - **warning**：警告。例如有撰寫錯誤，處理雖未停止但最好加以處理。
  - **error**：一般錯誤。因撰寫錯誤等原因，某項處理已停止且無法繼續。
  - **critical**：嚴重錯誤。比 error 更嚴重，應立即採取某種處置。

  有此標頭時，會通知使用者發生了某種錯誤。<br />
  使用者可變更通知的層級，通常為 error 以上。<br />
  SSP 會將錯誤記錄在錯誤日誌中，並在通知區域顯示錯誤圖示。

- **ErrorDescription \[SSP 擴充\]**：SHIORI 內部發生的錯誤詳細資訊。僅在有 ErrorLevel 時有效。<br />
  要表示多個錯誤時，以位元組值 1 分隔。<br />
  ErrorLevel 與 ErrorDescription 的元素數量必須相同。

- **BalloonOffset \[SSP 擴充\]**：balloon 的偏移值（X,Y）。

- **Reference0**：要傳送 Communicate 時，接收方 ghost 的 `\0` 側名稱。

- **Reference1～**：Communicate 的附加資訊。<br />
  回應的 Reference1＝SSTP Communicate 的 Reference0＝接收方 OnCommunicate 的 Reference2<br />
  請注意，由於相容性問題，位置會如上所示錯開。

- **Age \[SSP 擴充\]**：Communicate 的世代數。首次為零，每次往返後 +1。<br />
  雖為 SSP 擴充，實際上是 SHIORI/2.x 相容性處理。

- **MarkerSend \[SSP 擴充\]**：Communicate 期間要顯示在「對方」的 balloon 標記字串。<br />
  以 SSTP 的 Marker 標頭傳送。

- **X-SSTP-PassThru-(任意字串) \[SSP 2.5.03～擴充\]**：僅在收到 SSTP 事件通知時的回應中，此標頭會原樣附加至 SSTP 回應。<br />
  非 SSTP 時會被忽略。<br />
  可以指定多個標頭，但要回傳多個時，請使用不同的標頭名稱。<br />
  （舊標頭名稱：X-SSTP-Return- 預定廢止）
