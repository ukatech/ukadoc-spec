# system.network.adapter.(key)

**カテゴリ:** Property system

A list of network adapters and connection profiles (such as VPN and PPPoE), along with their states. While [system.network.(key)](system.network.md) reports only one outbound connection, this list includes disconnected entries as well. Read-only.

- **system.network.adapter.count**: Number of entries in the list.
- **system.network.adapter.index(ID).(key)**: The entry at ID (zero-based). ID ranges from 0 to count - 1. Connection profiles come first, followed by adapters. The order may change depending on the OS state, so ghosts should look up entries by name.
- **system.network.adapter(name).(key)**: Looks up an entry by name, case-insensitively. If multiple entries have the same name, returns the first one (connection profiles come first). Names may contain `(` or `)`.

The strings that can be used for (key) are as follows.

- **name**: The name. Ghosts use this as the key to refer to an entry. On Windows, this is the name of the connection profile (RAS phonebook entry) or the name displayed by the OS for the adapter (such as `Wi-Fi`).
- **type**: The type: ethernet, wifi, vpn, ppp, cellular, bluetooth, or other. For connection profiles, this is vpn for VPNs and ppp for PPPoE or dial-up. Adapters created by third-party VPN software (such as WireGuard or OpenVPN) are not vpn; they are other or another type.
- **status**: The state: connected, connecting, disconnected, disconnecting, or unknown. On Windows, the state is never disconnecting.
- **ipaddress**: IP addresses. IPv4 and IPv6 addresses are listed, separated by byte value 1. Empty when disconnected. Loopback and link-local addresses are excluded.
- **downlink**: Downstream link speed (Mbps). The format is the same as downlink in [system.network.(key)](system.network.md). -1 if unknown.
- **uplink**: Upstream link speed (Mbps). -1 if unknown.
- **controllable**: If 1, the entry can be connected or disconnected with [`\![execute,network,connect]` and `\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md). Otherwise, 0. On Windows, only connection profiles (VPN, PPPoE, and dial-up) are 1; physical adapters and adapters from third-party VPN software are 0.
- **default**: If 1, the entry has the default outbound route. This is the same connection reported by `status`, `type`, `downlink`, and other keys in [system.network.(key)](system.network.md). If none exists, all entries are 0.

Excluded from the list: loopback and OS-internal virtual adapters (tunnels such as Teredo, 6to4, and IP-HTTPS, and Wi-Fi Direct virtual adapters). MAC addresses and SSIDs cannot be obtained (wireless LANs appear only as adapters of type wifi, and the connected network cannot be identified; OS location permission is not required).<br />
Retrieval fails for nonexistent names or IDs and misspelled keys (it does not return an empty string).<br />
Values are based on a check performed within approximately the last second. State changes are reported by [OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md).

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
