# モニター情報

**カテゴリ:** プロパティシステム \> 型

モニター1台の情報。モニターを番号で指定する書き方と、ゴーストのスコープIDのウインドウが表示されているモニターを指定する書き方がある。モニター番号もスコープIDも0から始まる。

## 取得できるもの

| 内容 | 番号で指定する例 | スコープで指定する例 |
|---|---|---|
| 作業領域(左,上,右,下) | [`system.monitor.index(0).work`](../system.monitor.index-ID-.work.md) | [`currentghost.scope(0).currentmonitor.work`](../currentghost.scope-ID-.currentmonitor.work.md) |
| 矩形座標(左,上,右,下) | [`system.monitor.index(0).rect`](../system.monitor.index-ID-.rect.md) | [`currentghost.scope(0).currentmonitor.rect`](../currentghost.scope-ID-.currentmonitor.rect.md) |
| 色深度 | [`system.monitor.index(0).bpp`](../system.monitor.index-ID-.bpp.md) | [`currentghost.scope(0).currentmonitor.bpp`](../currentghost.scope-ID-.currentmonitor.bpp.md) |
| DPI | [`system.monitor.index(0).dpi`](../system.monitor.index-ID-.dpi.md) | [`currentghost.scope(0).currentmonitor.dpi`](../currentghost.scope-ID-.currentmonitor.dpi.md) |
| プライマリモニターなら1、それ以外は0 | [`system.monitor.index(0).primary`](../system.monitor.index-ID-.primary.md) | [`currentghost.scope(0).currentmonitor.primary`](../currentghost.scope-ID-.currentmonitor.primary.md) |
| OS側のデスクトップ壁紙 | [`system.monitor.index(0).wallpaper.path`](../system.monitor.index-ID-.wallpaper.md) | なし |

モニターの数は[system.monitor.count](../system.monitor.count.md)で取得する。
