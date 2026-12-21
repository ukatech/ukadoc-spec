# 螢幕資訊

**カテゴリ:** 屬性系統 \> 型別

單一螢幕的資訊。可以依編號指定螢幕，也可以指定顯示 ghost 的 scope ID 對應視窗的螢幕。螢幕編號與 scope ID 都從 0 開始。

| 屬性名稱 | 依編號指定的範例 | 依 scope 指定的範例 | 內容 |
|---|---|---|---|
| work | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) | 工作區域（左,上,右,下） |
| rect | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) | 矩形座標（左,上,右,下） |
| bpp | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) | 色彩深度 |
| dpi | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) | DPI |
| primary | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) | 主螢幕為 1，否則為 0 |
| wallpaper.(鍵) | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | 無 | 作業系統的桌面桌布 |

螢幕數量可透過 [system.monitor.count](../system.monitor.count.md) 取得。
