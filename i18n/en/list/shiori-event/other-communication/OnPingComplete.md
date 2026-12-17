# OnPingComplete

**カテゴリ:** Other communication events

Occurs when `\![execute,ping]` has completed the specified number of pings.

- **Reference0**: The exact string specified by --event
- **Reference1**: Source address \[`\1`\] Total number of transmissions \[`\1`\] Number of successes \[`\1`\] Number of failures; \[`\1`\] is byte value 1
- **Reference2**: "OK" or error information \[`\1`\] Reply address \[`\1`\] RTT (round-trip time in ms); \[`\1`\] is byte value 1<br />
  Reference2 and subsequent references contain information for each ping sent. In Progress events, this information is incomplete.<br />
  For error information, see the [Status field of the ICMP_ECHO_REPLY Structure](https://learn.microsoft.com/ja-jp/windows/win32/api/ipexport/ns-ipexport-icmp_echo_reply).

**対応:** SSP
