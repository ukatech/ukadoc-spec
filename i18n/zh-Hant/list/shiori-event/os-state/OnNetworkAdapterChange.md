# OnNetworkAdapterChange

**カテゴリ:** OS 狀態事件

網路介面卡或連線設定檔（VPN、PPPoE 等）的狀態變更時發生。每個變更的項目各發生一次。這是與 [OnNetworkStatusChange](OnNetworkStatusChange.md)（對外連線整體的變化）不同的事件，兩者都可能發生。僅在啟動後立即以 NOTIFY 通知。

- **Reference0**: 項目名稱。與 [system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md) 相同。
- **Reference1**: 新狀態。為 connected（已連線）、connecting（連線中）、disconnected（已斷線）、disconnecting（斷線中）、unknown（不明）其中之一。與 [status](../../propertysystem/property-system/system.network.adapter.md) 相同。

不會通知 SSP 啟動時的狀態，只會通知啟動後發生的變化。新發現已連線的項目時為 connected，從清單中消失時（例如斷線後整個介面卡都會消失的 VPN 軟體）為 disconnected。<br />
變化透過 OS 通知（例如 IP 位址變化）及每分鐘一次的檢查來偵測，因此可能延遲數秒。有時可能無法偵測連線中的狀態（connecting）。<br />
與通知 [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) 完成的 [OnExecuteNetworkComplete](../other-communication/OnExecuteNetworkComplete.md) 之間，發生順序不固定。

**対応:** SSP 2.9.53
