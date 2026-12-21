# `\![execute,network,connect,名前,オプション...]` `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** 未分类命令

连接（`connect`）或断开（`disconnect`）连接配置文件（VPN、PPPoE等）。名称可通过[system.network.adapter(名称).name](../../propertysystem/property-system/system.network.adapter.md)查询，仅可操作`controllable`为1的项目。

处理过程不会停止脚本执行（始终异步），完成时触发[OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md)，失败时触发[OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md)。

- 名称……连接配置文件的名称。也可通过`--name=名前`指定。不区分大小写。
- `--async=識別ID`……放入事件的Reference0中的标识符。指定以`On`开头的字符串时，事件名会变为该字符串（失败时为`識別IDFailure`）。`--event=`含义相同。
- `--timeout=ミリ秒`……`connect`的等待时间。省略时为60000（最大600000）。若未在规定时间内连接，则取消正在进行的连接并以`timeout`失败。单位为毫秒，与`http-get`等的`--timeout`（秒）不同。

`connect`仅使用OS中保存的凭据连接。如果没有保存凭据，不会显示OS连接对话框，而是以`nocredential`失败。如果已经连接，则不执行任何操作并返回成功。<br />
`disconnect`只断开该连接配置文件的连接，不会断开底层物理线路。如果尚未连接，则不执行任何操作并返回成功。如果正在连接，则取消连接。<br />
连接和断开请求会连同ghost名称一起记录在SSP的网络日志中。<br />
在`connect`过程中关闭或切换ghost时，会取消正在进行的连接（不会触发事件）。

在SSP设置“连接(1)”的“网络连接询问”中，如果设置了未连接网络时确认或禁止连接的时段，且当前情况符合这些条件，则会在`connect`前显示确认提示。拒绝后以`denied`失败（`disconnect`不会显示确认提示）。

!!! note "注意"
    只能从ghost的脚本中执行（不能从外部SSTP执行，以防止业务VPN等被外部断开）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
