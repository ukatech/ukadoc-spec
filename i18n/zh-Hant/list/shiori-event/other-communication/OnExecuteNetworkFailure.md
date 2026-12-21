# OnExecuteNetworkFailure

**カテゴリ:** 其他通訊事件

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) 或 [`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md) 失敗時發生。Reference 與 Complete 相同，但下列項目不同。

- **Reference3**: 失敗原因。為下列其中之一。
  - `notfound`……沒有該名稱的連線設定檔。
  - `notcontrollable`……無法連線或斷線的項目（例如實體介面卡，即 `controllable` 為 0 的項目）。
  - `nocredential`……執行 `connect` 時，OS 中沒有儲存的認證資訊（或連線時需要輸入）。不會顯示 OS 的連線對話方塊。
  - `denied`……未獲允許。原因可能是 OS 設定或帳戶限制（登入時間、帳戶停用、密碼過期、撥入權限、驗證遭拒、存取遭拒），或是在 `connect` 前的連線確認中被拒絕。
  - `timeout`……未在 `--timeout` 指定的時間內連線（連線中的嘗試會被取消）。
  - `other`……不屬於上述任何原因的失敗，例如無法連接伺服器、無法解析名稱。
- **Reference4**: OS 錯誤代碼。在 Windows 上為 RAS 錯誤代碼（raserror.h）。原因為 `notfound`、`notcontrollable` 或並非 OS 錯誤時為 0。

**対応:** SSP 2.9.53
