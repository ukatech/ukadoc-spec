# OnNetworkAdapterChange

**カテゴリ:** OS state event

Occurs when the state of a network adapter or connection profile (such as VPN or PPPoE) changes. It occurs once for each item that changed. This is a separate event from [OnNetworkStatusChange](OnNetworkStatusChange.md), which reports changes to overall external connectivity; both may occur. Reported via NOTIFY only immediately after startup.

- **Reference0**: The item name. Same as [system.network.adapter(name).name](../../propertysystem/property-system/system.network.adapter.md).
- **Reference1**: The new state: connected, connecting, disconnected, disconnecting, or unknown. Same as [status](../../propertysystem/property-system/system.network.adapter.md).

The state at SSP startup is not reported; only changes after startup are reported. A newly discovered connection is reported as connected, and an item that disappears from the list is reported as disconnected (as with VPN software that removes the adapter when disconnected).<br />
Changes are detected through OS notifications (such as IP address changes) and checks every minute, so there may be a delay of several seconds. The connecting state may not be detected.<br />
The order of this event and [OnExecuteNetworkComplete](../other-communication/OnExecuteNetworkComplete.md), which reports completion of [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md), is not fixed.

**対応:** SSP 2.9.53
