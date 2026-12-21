# `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** 未分类命令

断开连接配置文件（VPN、PPPoE等）。连接时使用[`\![execute,network,connect]`](bang-execute-network-connect.md)。参数、完成事件和执行条件与`connect`相同，请参阅该命令。但有以下区别。

- **--timeout=ミリ秒**: 这是`connect`的等待时间，与`disconnect`无关。
- 只断开该连接配置文件的连接，不会断开底层物理线路。
- 如果未连接，则不执行任何操作并返回成功。如果正在连接，则取消正在进行的连接。
- `connect`之前显示的“网络连接询问”确认提示不会在`disconnect`时显示。
- `nocredential`仅是`connect`的失败原因。
- 断开请求也会连同ghost名称一起记录在SSP的网络日志中。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
