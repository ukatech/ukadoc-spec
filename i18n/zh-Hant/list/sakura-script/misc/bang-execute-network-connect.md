# `\![execute,network,connect,名前,オプション...]`

**カテゴリ:** 未分類指令

連接連線設定檔（VPN、PPPoE 等）。中斷連線時使用 [`\![execute,network,disconnect]`](bang-execute-network-disconnect.md)。

處理時不會停止指令碼的執行（永遠非同步），完成時會觸發 [OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md)，失敗時會觸發 [OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md)。

- **名稱**: 連線設定檔的名稱。可透過 [system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md) 查詢，且只有 `controllable` 為 1 的項目可作為對象。不區分大小寫。也可使用 `--name=名前` 指定。
- **--async=識別ID**: 放入完成事件 Reference0 的識別碼。指定以 `On` 開頭的字串時，事件名稱會變成該字串（失敗時為 `識別IDFailure`）。`--event=識別ID` 的意義相同。
- **--timeout=ミリ秒**: 等待連線的時間。省略時為 60000（最大值為 600000）。若未在時間內連線，會取消進行中的連線並以 `timeout` 失敗。單位為毫秒，與 `http-get` 等的 `--timeout`（秒）不同。

僅使用儲存在 OS 中的認證資訊連線。若未儲存，則不會顯示 OS 的連線對話方塊，而是以 `nocredential` 失敗。若已連線，則不執行任何動作並回報成功。<br />
連線請求會連同 ghost 名稱記錄在 SSP 的網路記錄中。<br />
連線過程中若關閉或切換 ghost，進行中的連線會被取消（不會觸發事件）。

在 SSP 設定的「連線 (1)」中，若「網路連線詢問」設定了未連線至網路時的確認，或指定了禁止連線的時段，符合條件時會在連線前顯示確認提示。拒絕時會以 `denied` 失敗。

!!! note "註"
    只能從 ghost 的指令碼執行（無法從外部 SSTP 執行，以防止業務用 VPN 等連線被從外部中斷）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```
