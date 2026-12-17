# system.network.(key)

**カテゴリ:** Property system

The state of the network connection. The strings that can be used for (key) are as follows.

- **status**: Network connection status. Either online (connected) or offline (not connected).
- **ipaddress**: Local IP address.
- **type**: Connection type. One of bluetooth, cellular, ethernet, none, wifi, wimax, other, or unknown.
- **cost**: Connection cost category. One of unknown, unrestricted, fixed, or variable.
- **downlink**: Maximum downlink speed (Mbps).
- **downlink.estimate**: Estimated downlink speed (Mbps). A more conservative estimate calculated from measured values.
- **rx**: Total data received (bytes). The total starts at 0 when SSP starts and resets to 0 when SSP restarts. A decimal integer. (SSP 2.9.51 or later)
- **tx**: Total data sent (bytes). Otherwise the same as `rx`. (SSP 2.9.51 or later)
- **rx.rate**: Receive rate (bytes/second). The average over the last 5 seconds. A decimal integer. Falls to 0 while disconnected. (SSP 2.9.51 or later)
- **tx.rate**: Send rate (bytes/second). Otherwise the same as `rx.rate`. (SSP 2.9.51 or later)

`rx`, `tx`, `rx.rate`, and `tx.rate` measure traffic on the outgoing connection (the connection indicated by `status`, `type`, `downlink`, and so on). They count all traffic on that connection, including traffic from applications other than SSP, in the same way as the OS counters. For example, on Wi-Fi, the count may be slightly larger than the data transmitted. If the connection changes (for example, from Wi-Fi to wired), the totals do not reset; traffic on the new connection is added to them. While `status` is offline, the totals do not increase.<br />
Note the units. `downlink` is in Mbps (bits), while `rx`, `tx`, `rx.rate`, and `tx.rate` are in bytes. Downlink utilization can be calculated as `rx.rate * 8 / (downlink * 1000000)`.<br />
In versions of SSP before SSP 2.9.51, reading these keys returns an empty string.

**対応:** SSP 2.8.17
