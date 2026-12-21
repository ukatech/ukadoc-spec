# 显示器信息

**カテゴリ:** 属性系统 \> 类型

单台显示器的信息。可以通过编号指定显示器，也可以指定显示着 ghost 的 scope ID 对应窗口的显示器。显示器编号和 scope ID 均从 0 开始。

| 属性名 | 按编号指定的示例 | 按 scope 指定的示例 | 内容 |
|---|---|---|---|
| work | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) | 工作区域（左,上,右,下） |
| rect | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) | 矩形坐标（左,上,右,下） |
| bpp | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) | 色深 |
| dpi | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) | DPI |
| primary | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) | 主显示器为 1，否则为 0 |
| wallpaper.(键) | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | 无 | 操作系统的桌面壁纸 |

通过[system.monitor.count](../system.monitor.count.md)获取显示器数量。
