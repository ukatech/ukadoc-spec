# `\![execute,network,connect,名前,オプション...]` `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** 未分類指令

連接（`connect`）或中斷（`disconnect`）連線設定檔（VPN、PPPoE 等）。名稱可透過[system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md)查詢，只有`controllable`為 1 的項目適用。

處理時不會停止腳本執行（固定為非同步），完成時會觸發[OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md)，失敗時會觸發[OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md)。

- 名稱……連線設定檔的名稱。也可用`--name=名前`指定。不區分大小寫。
- `--async=識別ID`……填入事件的 Reference0 的識別碼。若指定以`On`開頭的字串，事件名稱就會變成該字串（失敗時為`識別IDFailure`）。`--event=`也有相同作用。
- `--timeout=ミリ秒`……`connect`的等待時間。省略時為 60000（最大值為 600000）。若未在時間內連線，會取消正在進行的連線並以`timeout`失敗。單位為毫秒，與`http-get`等的`--timeout`（秒）不同。

`connect`只使用儲存在 OS 中的認證資訊連線。若未儲存，則不會顯示 OS 的連線對話方塊，並以`nocredential`失敗。若已連線，則不執行任何動作並回報成功。<br />
`disconnect`只會中斷該連線設定檔的連線，不會中斷底層的實體連線。若未連線，則不執行任何動作並回報成功。若正在連線，則會取消。<br />
連線與中斷連線的要求會連同 ghost 名稱記錄在 SSP 的網路日誌中。<br />
在`connect`期間關閉或切換 ghost，會取消正在進行的連線（不會觸發事件）。

若在 SSP 的「接続(1)」設定中，透過「ネットワーク接続問い合わせ」設定了未連線時的確認或禁止連線的時段，符合條件時會在`connect`之前顯示確認。若拒絕，則以`denied`失敗（`disconnect`不會顯示確認）。

!!! note "註"
    只能從 ghost 的腳本執行（無法從外部 SSTP 執行，以免業務用 VPN 等連線被從外部中斷）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
