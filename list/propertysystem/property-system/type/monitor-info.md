# モニター情報

**カテゴリ:** プロパティシステム \> 型

モニター1台の情報。モニターを番号で指定する書き方と、ゴーストのスコープIDのウインドウが表示されているモニターを指定する書き方がある。モニター番号もスコープIDも0から始まる。

| プロパティ名 | 番号で指定する例 | スコープで指定する例 | 内容 |
|---|---|---|---|
| work | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) | 作業領域(左,上,右,下) |
| rect | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) | 矩形座標(左,上,右,下) |
| bpp | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) | 色深度 |
| dpi | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) | DPI |
| primary | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) | プライマリモニターなら1、それ以外は0 |
| wallpaper.(キー) | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | なし | OS側のデスクトップ壁紙 |

モニターの数は[system.monitor.count](../system.monitor.count.md)で取得する。
