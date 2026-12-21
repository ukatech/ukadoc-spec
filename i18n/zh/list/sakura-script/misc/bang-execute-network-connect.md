# `\![execute,network,connect,名前,オプション...]`

**カテゴリ:** 未分类命令

连接配置文件（VPN、PPPoE等）。断开时使用[`\![execute,network,disconnect]`](bang-execute-network-disconnect.md)。

处理过程不会停止脚本执行（始终为异步），完成时触发[OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md)，失败时触发[OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md)。

- **名称**: 连接配置文件的名称。可通过[system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md)查询，只有`controllable`为1的项目才可作为目标。不区分大小写。也可以用`--name=名前`指定。
- **--async=識別ID**: 填入完成事件的Reference0的标识符。如果指定以`On`开头的字符串，则事件名变为该字符串（失败时为`識別IDFailure`）。`--event=識別ID`含义相同。
- **--timeout=ミリ秒**: 等待连接的时间。省略时为60000（最大600000）。如果未在规定时间内连接，则取消正在进行的连接并以`timeout`失败。单位为毫秒，与`http-get`等的`--timeout`（秒）不同。

仅使用保存在OS中的凭据连接。如果没有保存凭据，则不显示OS连接对话框，而是以`nocredential`失败。如果已经连接，则不执行任何操作并返回成功。<br />
连接请求会连同ghost名称一起记录在SSP的网络日志中。<br />
如果在连接过程中关闭或切换ghost，则取消正在进行的连接（不会触发事件）。

如果在SSP设置“连接(1)”的“网络连接询问”中设置了未连接网络时确认或禁止连接的时段，且符合这些条件，则连接前会显示确认提示。拒绝后以`denied`失败。

!!! note "注"
    只能从ghost脚本执行（不能从外部SSTP执行，以防业务VPN等被外部断开）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```
