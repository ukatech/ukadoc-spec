# system.network.adapter.(key)

**カテゴリ:** Property system

A list of network adapters and connection profiles (such as VPN and PPPoE), with their respective states. Whereas [system.network.(key)](system.network.md) shows only one connection to the outside network, this list includes disconnected items as well. Read-only.

- **system.network.adapter.count**: Number of items in the list.
- **system.network.adapter.index(ID).(key)**: The item at ID (zero-based). ID ranges from 0 to count - 1. Connection profiles appear first, followed by adapters. The order may change depending on the OS state, so ghosts should look up items by name.
- **system.network.adapter(name).(key)**: Looks up an item by name, case-insensitively. If multiple items have the same name, returns the first one (connection profiles come first). Names may contain `(` or `)`.

The strings that can be used for (key) are listed below.

- **name**: The name used as the key when a ghost refers to an item. On Windows, this is the name of the connection profile (RAS phone-book entry) or the name displayed by the OS for an adapter (such as `Wi-Fi`).
- **type**: The type: ethernet, wifi, vpn, ppp, cellular, bluetooth, or other. Connection profiles are vpn for VPNs and ppp for PPPoE or dial-up. Adapters created by third-party VPN software such as WireGuard or OpenVPN are not vpn; they are classified as other or another type.
- **status**: The state: connected, connecting, disconnected, disconnecting, or unknown. On Windows, the state is never disconnecting.
- **ipaddress**: IP addresses. IPv4 and IPv6 addresses are separated by byte value 1. Empty when disconnected. Loopback and link-local addresses are excluded.
- **downlink**: Downlink speed (Mbps). The format is the same as downlink in [system.network.(key)](system.network.md). -1 if unknown.
- **uplink**: Uplink speed (Mbps). -1 if unknown.
- **controllable**: If 1, the item can be connected or disconnected using [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) and [`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md). Otherwise, 0. On Windows, only connection profiles (VPN, PPPoE, and dial-up) are 1; physical adapters and adapters from third-party VPN software are 0.
- **default**: If 1, the item has the default route to the outside network. This is the same connection shown by `status`, `type`, `downlink`, and other keys in [system.network.(key)](system.network.md). If there is no default route, all items are 0.

Items not listed: loopback and OS-internal virtual adapters (tunnels such as Teredo, 6to4, and IP-HTTPS, and Wi-Fi Direct virtual adapters). MAC addresses and SSIDs cannot be obtained (wireless LANs are listed only as adapters of type wifi; the connected network cannot be determined. OS location permission is not required).<br />
Retrieval fails for nonexistent names or IDs and misspelled keys; it does not return an empty string.<br />
Values are based on a check made within approximately the last second. State changes are reported by [OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md).

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
