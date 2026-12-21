# `\![execute,network,connect,名前,オプション...]`

**カテゴリ:** Uncategorized commands

Connects a connection profile (such as VPN or PPPoE). To disconnect, use [`\![execute,network,disconnect]`](bang-execute-network-disconnect.md).

The operation proceeds without stopping script execution (always asynchronously). On completion, [OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md) occurs; on failure, [OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md) occurs.

- **Name**: The name of a connection profile. It must be a profile that can be found through [system.network.adapter(name).name](../../propertysystem/property-system/system.network.adapter.md) and whose `controllable` value is 1. The name is case-insensitive. It can also be specified as `--name=名前`.
- **--async=ID**: An identifier passed in Reference0 of the completion event. If a string beginning with `On` is specified, it becomes the event name (or `識別IDFailure` on failure). `--event=識別ID` has the same meaning.
- **--timeout=milliseconds**: The time to wait for a connection. The default is 60000, and the maximum is 600000. If the connection is not established in time, the attempt is canceled and fails with `timeout`. The unit is milliseconds, unlike the `--timeout` option in `http-get` and similar commands, which uses seconds.

Connects using only credentials saved in the OS. If none are saved, the operation fails with `nocredential` without showing the OS connection dialog. If already connected, it succeeds without doing anything.<br />
Connection requests are recorded in the SSP network log with the ghost name.<br />
If the ghost is closed or switched while a connection attempt is in progress, the attempt is canceled and no event occurs.

If SSP's “Network connection confirmation” setting under “Connection (1)” is configured to prompt when offline or to specify times when connections are prohibited, a confirmation appears before connecting when applicable. Refusing it causes the operation to fail with `denied`.

!!! note "Note"
    This command can only be executed from a ghost script, not from external SSTP. This prevents external disconnection of business VPNs and similar connections.

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```
