# OnExecuteWebSocket_SSLInfo

**カテゴリ:** Other communication events

Occurs when an SSL/TLS connection is established for a wss:// connection. It occurs only on the initial connection, regardless of whether the Upgrade succeeds or fails. The event name is always fixed and cannot be changed by the --async option. As of \[2.9.47\], it also occurs when the Upgrade succeeds (previously, it did not occur on success).

- **Reference0**: The event identifier specified by the --async option in Sakura Script.
- **Reference1～**: [Same as Reference1 onward in OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md).

**対応:** SSP 2.8.05
