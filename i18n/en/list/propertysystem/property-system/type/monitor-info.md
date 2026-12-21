# Monitor information

**カテゴリ:** Property system \> type

Information about one monitor. A monitor can be specified by number or by the scope ID of a ghost window displayed on it. Both monitor numbers and scope IDs start at 0.

## Available properties

| Description | Example by number | Example by scope |
|---|---|---|
| Work area (left, top, right, bottom) | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) |
| Rectangle coordinates (left, top, right, bottom) | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) |
| Color depth | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) |
| DPI | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) |
| 1 if the monitor is primary, 0 otherwise | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) |
| OS desktop wallpaper | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | None |

The number of monitors can be obtained with [system.monitor.count](../system.monitor.count.md).
