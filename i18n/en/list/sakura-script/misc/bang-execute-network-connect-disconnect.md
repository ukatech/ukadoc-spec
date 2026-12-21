# `\![execute,network,connect,名前,オプション...]` `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** Uncategorized commands

Connects (`connect`) or disconnects (`disconnect`) a connection profile (such as VPN or PPPoE). The name can be obtained from [system.network.adapter(name).name](../../propertysystem/property-system/system.network.adapter.md); only entries whose `controllable` value is 1 are supported.

The operation proceeds without stopping script execution (always asynchronously). [OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md) occurs when it completes, and [OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md) occurs if it fails.

- Name: The name of the connection profile. It can also be specified with `--name=名前`. Case-insensitive.
- `--async=識別ID`: An identifier placed in Reference0 of the event. If a string beginning with `On` is specified, it becomes the event name (`識別IDFailure` on failure). `--event=` has the same meaning.
- `--timeout=ミリ秒`: The wait time for `connect`. Defaults to 60000 (maximum 600000). If the connection is not established within this time, the attempt is canceled and fails with `timeout`. The unit is milliseconds, unlike `--timeout` for `http-get` and similar commands, which uses seconds.

`connect` uses only credentials saved by the OS. If none are saved, it fails with `nocredential` without displaying the OS connection dialog. If already connected, it succeeds without doing anything.<br />
`disconnect` disconnects only that connection profile, not the underlying physical connection. If not connected, it succeeds without doing anything. If a connection attempt is in progress, it cancels it.<br />
Connection and disconnection requests are recorded in the SSP network log with the ghost's name.<br />
If the ghost is closed or switched during `connect`, the connection attempt is canceled (no event occurs).

In SSP settings, under "Connection (1)" and "Network connection inquiry", a confirmation can be configured for when the network is disconnected or for specified times when connections are prohibited. If either applies, a confirmation appears before `connect`. If denied, it fails with `denied` (no confirmation appears for `disconnect`).

!!! note "Note"
    This can only be executed from a ghost's script, not from external SSTP, to prevent external parties from disconnecting connections such as corporate VPNs.

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
