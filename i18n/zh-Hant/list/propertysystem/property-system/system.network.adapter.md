# system.network.adapter.(キー)

**カテゴリ:** 屬性系統

網路介面卡與連線設定檔（VPN、PPPoE 等）的清單及各自的狀態。[system.network.(キー)](system.network.md)只顯示一條「對外連線」，此處則會列出包含未連線項目在內的所有項目。唯讀。

- **system.network.adapter.count**: 清單中的項目數。
- **system.network.adapter.index(ID).(キー)**: 第 ID 個項目（從 0 開始）。ID 的範圍為 0 到 count - 1。連線設定檔排在前面，接著是介面卡。順序可能因 OS 狀態而改變，因此 ghost 最好依名稱查詢。
- **system.network.adapter(名前).(キー)**: 依名稱查詢。不區分大小寫。有多個同名項目時，會取得第一個項目（連線設定檔優先）。名稱中可以包含`(`或`)`。

（鍵）可填入的字串如下。

- **name**: 名稱。ghost 用來指定項目的鍵。在 Windows 上，連線設定檔（RAS 電話簿項目）使用其名稱，介面卡則使用 OS 顯示的名稱（如 `Wi-Fi`）。
- **type**: 類型。ethernet、wifi、vpn、ppp、cellular、bluetooth、other 其中之一。連線設定檔中，VPN 為 vpn，PPPoE、撥接為 ppp。其他廠商的 VPN 軟體（如 WireGuard、OpenVPN）建立的介面卡不會是 vpn，而是 other 等類型。
- **status**: 狀態。connected（已連線）、connecting（連線中）、disconnected（已中斷連線）、disconnecting（中斷連線中）、unknown（未知）其中之一。在 Windows 上不會出現 disconnecting。
- **ipaddress**: IP 位址。IPv4、IPv6 位址以位元組值 1 分隔列出。未連線時為空。不包含迴路位址與連結本機位址。
- **downlink**: 下行連結速度（Mbps）。格式與 [system.network.(キー)](system.network.md) 的 downlink 相同。未知時為 -1。
- **uplink**: 上行連結速度（Mbps）。未知時為 -1。
- **controllable**: 為 1 時，可使用 [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)、[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)連線及中斷連線。否則為 0。在 Windows 上只有連線設定檔（VPN、PPPoE、撥接）為 1，實體介面卡及其他廠商 VPN 軟體的介面卡為 0。
- **default**: 為 1 時，表示具有對外的預設路由。與 [system.network.(キー)](system.network.md) 的 `status`、`type`、`downlink` 等所顯示的連線相同。若沒有，則全部為 0。

不列入清單的項目：迴路介面、OS 內部的虛擬介面卡（Teredo、6to4、IP-HTTPS 等通道，以及 Wi-Fi Direct 虛擬介面卡）。無法取得 MAC 位址與 SSID（無線區域網路只會列為類型為 wifi 的介面卡，無法得知連線的網路，也不需要 OS 的位置資訊權限）。<br />
名稱或 ID 不存在，或鍵拼寫錯誤時，取得會失敗（不會回傳空字串）。<br />
值為最近約 1 秒內查詢的結果。狀態變更時會透過 [OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md) 通知。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
