# OnNetworkStatusChange

**カテゴリ:** OS state events

Occurs when the network connection status changes.<br />
Immediately after startup, it is sent as a NOTIFY.

- **Reference0**: online or offline.
- **Reference1**: A byte value 1-delimited list of IP addresses assigned to the current machine.
- **Reference2**: Connection type. \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : Cellular network or standard PPP (excluding PPPoE, etc.)<br />
  ethernet : Ethernet (wired LAN)<br />
  none : No connection<br />
  wifi : Wireless LAN<br />
  wimax : WiMAX<br />
  other : Other or unidentified<br />
  unknown : Detection failed
- **Reference3**: A number indicating the maximum download speed of the connection, in Mbps. \[SSP 2.4.22\]
- **Reference4**: A number indicating the estimated effective download speed of the connection, in Mbps. \[SSP 2.5.26\]<br />
  This has the same value as Reference3 if traffic statistics cannot be obtained or are inaccurate.
- **Reference5**: Indicates whether the connection is metered. \[SSP 2.6.15\]<br />
  unknown : Not configured or unknown<br />
  unrestricted : Fully unlimited<br />
  fixed : Fixed plan with a data limit<br />
  variable : Metered<br />
  Setting a connection as metered in Windows 10/11 results in fixed.

**対応:** SSP
