# OnNetworkAdapterChange

**カテゴリ:** OS state event

Occurs when the state of a network adapter or connection profile (such as VPN or PPPoE) changes. It occurs once for each changed item. This is a separate event from [OnNetworkStatusChange](OnNetworkStatusChange.md), which reports changes to the overall external connection; both may occur. It is sent as NOTIFY only immediately after startup.

- **Reference0**: The item name. Same as [system.network.adapter(name).name](../../propertysystem/property-system/system.network.adapter.md).
- **Reference1**: The new state. One of connected, connecting, disconnected, disconnecting, or unknown. Same as [status](../../propertysystem/property-system/system.network.adapter.md).

The state at SSP startup is not reported; only changes after startup are reported. When an active connection is newly discovered, the state is connected. When an item disappears from the list, the state is disconnected (as with VPN software that removes the adapter on disconnection).<br />
Changes are detected through OS notifications (such as IP address changes) and checks every 1 minute, so they may be delayed by a few seconds. The connecting state may not be detected.<br />
There is no guaranteed order between this event and [OnExecuteNetworkComplete](../other-communication/OnExecuteNetworkComplete.md), which reports completion of [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md).

**対応:** SSP 2.9.53
