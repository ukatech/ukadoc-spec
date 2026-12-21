# OnNetworkStatusChange

**カテゴリ:** OS state event

Occurs when the network connection state changes.<br />
Reported via NOTIFY only immediately after startup.

- **Reference0**: online or offline.
- **Reference1**: A list of the byte values of the IP address assigned to the current machine, separated by 1.
- **Reference2**: Connection type. \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : Mobile network or standard PPP (excluding PPPoE, etc.)<br />
  ethernet : Ethernet (wired LAN)<br />
  none : No connection<br />
  wifi : Wireless LAN<br />
  wimax : WiMAX<br />
  other : Other or unknown<br />
  unknown : Detection failed
- **Reference3**: The maximum download speed of the connection, in Mbps. \[SSP 2.4.22\]
- **Reference4**: The estimated effective download speed of the connection, in Mbps. \[SSP 2.5.26\]<br />
  This is the same as Reference3 if traffic statistics are unavailable or inaccurate.
- **Reference5**: Indicates whether the connection is metered. \[SSP 2.6.15\]<br />
  unknown : Unspecified or unknown<br />
  unrestricted : Fully unlimited<br />
  fixed : Fixed plan with a data limit<br />
  variable : Metered<br />
  Setting a connection as metered in Windows 10/11 results in fixed.

The current values can also be read from [system.network.(key)](../../propertysystem/property-system/system.network.md). Per-adapter state changes are reported by [OnNetworkAdapterChange](OnNetworkAdapterChange.md).

**対応:** SSP
