# system.network.adapter.(キー)

**カテゴリ:** 屬性系統

網路介面卡與連線設定檔（VPN、PPPoE 等）的清單及各自的狀態。[system.network.(キー)](system.network.md)只顯示一條「對外連線」，此處則會列出包含未連線項目在內的所有項目。唯讀。

- **system.network.adapter.count**: 清單中的項目數。
- **system.network.adapter.index(ID).(キー)**: 第 ID 個項目（從 0 開始）。ID 的範圍為 0 到 count - 1。排列順序為連線設定檔在前，接著是介面卡。順序可能因 OS 狀態而改變，因此 ghost 最好依名稱查詢。
- **system.network.adapter(名前).(キー)**: 依名稱查詢。不區分大小寫。如果有多個相同名稱，會取得第一個項目（連線設定檔在前）。名稱中可以包含`(`或`)`。

(キー)可填入的字串如下。

- **name**: 名稱。ghost 用來指向項目的鍵。在 Windows 中，連線設定檔（RAS 電話簿項目）使用其名稱，介面卡則使用 OS 顯示的名稱（如`Wi-Fi`）。
- **type**: 類型。為 ethernet、wifi、vpn、ppp、cellular、bluetooth、other 其中之一。連線設定檔若為 VPN 則為 vpn，若為 PPPoE 或撥號連線則為 ppp。其他廠商的 VPN 軟體（如 WireGuard、OpenVPN）建立的介面卡不會是 vpn，而會是 other 等類型。
- **status**: 狀態。為 connected（已連線）、connecting（連線中）、disconnected（已中斷連線）、disconnecting（中斷連線中）、unknown（未知）其中之一。在 Windows 中不會是 disconnecting。
- **ipaddress**: IP 位址。IPv4 和 IPv6 位址以位元組值 1 分隔並列出。未連線時為空。不包含迴路位址和連結本地位址。
- **downlink**: 下行鏈路速度（Mbps）。格式與[system.network.(キー)](system.network.md)的 downlink 相同。未知時為 -1。
- **uplink**: 上行鏈路速度（Mbps）。未知時為 -1。
- **controllable**: 若為 1，可透過[`\![execute,network,connect]`・`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md)連線或中斷連線，否則為 0。在 Windows 中，只有連線設定檔（VPN、PPPoE、撥號連線）為 1，實體介面卡和其他廠商 VPN 軟體的介面卡均為 0。
- **default**: 若為 1，表示具有對外的預設路由。與[system.network.(キー)](system.network.md)的`status`、`type`、`downlink`等所顯示的連線相同。若沒有，則全部為 0。

清單中不包含：迴路介面、OS 內部的虛擬介面卡（Teredo、6to4、IP-HTTPS 等通道，以及 Wi-Fi Direct 虛擬介面卡）。無法取得 MAC 位址和 SSID（無線區域網路只會以 wifi 類型的介面卡列出，無法得知連線的網路，也不需要 OS 的位置資訊權限）。<br />
若名稱或 ID 不存在，或鍵的拼寫有誤，取得會失敗（不會回傳空字串）。<br />
值為最近約 1 秒內查詢的結果。狀態變更時會透過[OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md)通知。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
