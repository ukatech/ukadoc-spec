# Monitor information

**カテゴリ:** Property system \> Type

Information about a single monitor. A monitor can be specified by number or by the ghost scope ID of a window displayed on it. Both monitor numbers and scope IDs start at 0.

| Property name | Example specified by number | Example specified by scope | Description |
|---|---|---|---|
| work | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) | Work area (left, top, right, bottom) |
| rect | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) | Rectangle coordinates (left, top, right, bottom) |
| bpp | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) | Color depth |
| dpi | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) | DPI |
| primary | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) | 1 for the primary monitor, 0 otherwise |
| wallpaper.(key) | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | None | OS desktop wallpaper |

The number of monitors can be retrieved with [system.monitor.count](../system.monitor.count.md).
