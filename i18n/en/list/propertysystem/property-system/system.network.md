# system.network.(key)

**カテゴリ:** Property system

Network connection state. The strings that can be used for (key) are as follows.

- **status**: Network connection state: online (connected) or offline (not connected).
- **ipaddress**: Local IP address.
- **type**: Connection type: bluetooth, cellular, ethernet, none, wifi, wimax, other, or unknown.
- **cost**: Connection cost category: unknown, unrestricted, fixed, or variable.
- **downlink**: Maximum downstream link speed (Mbps).
- **downlink.estimate**: Estimated downstream link speed (Mbps). A more conservative estimate calculated from measurements.
- **rx**: Total data received (bytes). The total starts at 0 when SSP starts and resets to 0 when SSP restarts. A decimal integer. (SSP 2.9.51 and later)
- **tx**: Total data sent (bytes). Otherwise the same as `rx`. (SSP 2.9.51 and later)
- **rx.rate**: Receive rate (bytes/second). The average over the last 5 seconds. A decimal integer. Drops to 0 while disconnected. (SSP 2.9.51 and later)
- **tx.rate**: Send rate (bytes/second). Otherwise the same as `rx.rate`. (SSP 2.9.51 and later)

`rx`, `tx`, `rx.rate`, and `tx.rate` measure traffic on the outbound connection (the connection reported by `status`, `type`, `downlink`, and other keys). They count all traffic on that connection, including traffic from applications other than SSP, using the same counts as the OS counters. For example, on Wi-Fi, the count may be slightly higher than the actual data transferred. When the connection changes (for example, from Wi-Fi to wired), the totals do not reset; traffic on the new connection is added to them. The totals do not increase while `status` is offline.<br />
Note the units: `downlink` is in Mbps (bits), while `rx`, `tx`, `rx.rate`, and `tx.rate` are in bytes. Downstream utilization can be calculated as `rx.rate * 8 / (downlink * 1000000)`.<br />
In versions of SSP earlier than SSP 2.9.51, reading these keys returns an empty string.

Per-adapter states and connection profiles such as VPNs can be read through [system.network.adapter.(key)](system.network.adapter.md).

**対応:** SSP 2.8.17
