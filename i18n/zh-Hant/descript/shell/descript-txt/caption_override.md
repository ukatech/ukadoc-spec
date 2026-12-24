# shell 覆寫

## 運作方式

ghost 的 `descript.txt`（`ghost/master/descript.txt`）與 shell 的 `descript.txt`（`shell/シェル名/descript.txt`）有一些可共同使用的項目。寫在 ghost 端的項目是所有 shell 共用的設定；寫在 shell 端的項目則僅在使用該 shell 期間覆寫 ghost 端的設定。這稱為 shell 覆寫。

SSP 載入 shell 時，會依預設值、ghost 的 `descript.txt`、shell 的 `descript.txt` 的順序疊加設定。疊加是以項目而非檔案為單位。未寫在 shell 端的項目會保留 ghost 端的值。

![依預設值、ghost、shell 的順序疊加，各項目使用最上層寫入的值。兩邊都寫入的 sakura.balloon.offsetx 使用 shell 的值，僅寫在 ghost 的 sakura.balloon.offsety 使用 ghost 的值，兩邊都沒寫的 kero.seriko.defaultsurface 使用預設值](../../../assets/image/shell-override-layer.svg)

上圖中的設定寫法如下。

ghost/master/descript.txt（僅列出相關行）

```
sakura.balloon.offsetx,20
sakura.balloon.offsety,80
```

shell/summer/descript.txt（僅列出相關行）

```
seriko.dpi,120
sakura.balloon.offsetx,-10
```

`offsetx` 和 `offsety` 是不同項目，因此即使 shell 端只寫了 `offsetx`，`offsety` 仍會保留 ghost 端的 80。

## 要寫在哪一端

| 項目 | 寫入位置 | 兩邊都寫入時 |
|---|---|---|
| `shiori` `makoto` `sstp.*` `icon` `install.accept` `name.allowoverride` `seriko.defaultsurfacedirectoryname` 等僅列於 [ghost 的 descript.txt](../../ghost/descript-txt/index.md) 的項目 | ghost | - |
| `menu,hidden` 與 dressup（`bindgroup` `bindoption` `menuitem` `menuitemex` `sakura.menu` 等） | shell | dressup 不會被覆寫，部分項目會發生重複定義錯誤。僅寫在 shell 端 |
| `charset` `type` `name` `id` `craftman` `craftmanw` `craftmanurl` `homeurl` `readme` `metainfo` 等 | 各自 | 不存在覆寫關係。ghost 端是 ghost 本身的資訊，shell 端是 shell 本身的資訊 |
| [balloon](balloon.md) [default.balloon.path](default.balloon.path.md) | 任一端 | shell 端優先，但也有與推薦 balloon 及使用者選擇之間的優先順序。參閱 [balloon](balloon.md) |
| 標註「也可寫在 ghost 端的 descript.txt」的項目 | 任一端 | shell 端優先（如本頁所述） |

建議將所有 shell 都相同的值寫在 ghost 端，將隨 shell 的圖像或大小而異的值寫在 shell 端。

## 全域指定與各角色的指定

同時提供全域指定（如 `seriko.alignmenttodesktop`）與各角色指定（如 `sakura.seriko.alignmenttodesktop`）的項目，其優先順序由指定方式及寫在 ghost 或 shell 端的組合決定。不同項目的順序有所不同。

![seriko.alignmenttodesktop 和 seriko.overlap.ratio 的優先順序為 shell 的各角色指定、shell 的全域指定、ghost 的各角色指定、ghost 的全域指定。balloon.defaultsurface 的優先順序為 shell 的各角色指定、ghost 的各角色指定、shell 的全域指定、ghost 的全域指定](../../../assets/image/shell-override-order.svg)

- [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) 和 [seriko.overlap.ratio](seriko.overlap.ratio.md) 若在 shell 端寫入全域指定，會清除此前讀取的所有各角色指定。不僅 ghost 端的指定會被清除，同一個 shell 的 `descript.txt` 中寫在其上方的指定也會被清除，因此在 shell 端應先寫全域指定，再寫各角色指定。
- [balloon.defaultsurface](balloon.defaultsurface.md) 的各角色指定即使寫在 ghost 端，也優先於全域指定。若要在 shell 端變更，請寫入各角色的項目。
- [balloon.dontmove](balloon.dontmove.md) 和 [balloon.syncscale](balloon.syncscale.md) 只要全域或各角色指定其中之一為 true 就會生效。ghost 端的全域指定為 true 時，即使在 shell 端將各角色指定寫為 false 也無法停用。請在 shell 端寫入如 `balloon.dontmove,false` 的全域指定。

## 容易出錯的地方

### balloon 的位置（帶方向的項目）

[sakura.balloon.offsetx](sakura.balloon.offsetx.md) 等帶有表示方向的單一字元（l / r / c / b）的項目，會作為與不帶方向的項目不同的項目來覆寫。之後若有帶方向的值，則使用該值。

| ghost 端 | shell 端 | 顯示於左側時的值 |
|---|---|---|
| `sakura.balloon.offsetx,20` | `sakura.balloon.offsetx,-10` | -10 |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetx,-10` | 20（保留 ghost 端的 `offsetxl`） |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetxl,-10` | -10 |

若在 ghost 端寫了帶方向的項目，也應在 shell 端寫入相同方向的項目。

### 名稱

若 ghost 端的 [name.allowoverride](../../ghost/descript-txt/name.allowoverride.md) 為 0，則不會使用 shell 端的 `sakura.name` `kero.name` `char*.name` `sakura.name2` `sakura.friend.name`。

### 預設位置

如 `sakura.defaultx` 和 `sakura.defaultleft` 這類指定相同軸的兩個項目會一併覆寫。只要在 shell 端寫入其中任一項，就不會使用 ghost 端的兩項指定。此外，若透過[同名的 SHIORI Resource](../../../list/shiori-resource/ghost/sakura.defaultx.md) 回傳值，則該值優先於兩邊的 `descript.txt`。

### 停止覆寫並還原預設值

無法從 shell 端將 ghost 端的指定還原為「未寫入」狀態。若要還原預設值，請在 shell 端寫入與預設值相同的值（如 `sakura.balloon.offsetx,0`）。<br />
對於預設位置（如 `sakura.defaultx`）這類「未寫入」有特殊意義且沒有可產生相同行為的值的項目，無法從 shell 端取消。若要依 shell 分別變更，請勿寫在 ghost 端。

## 填寫檔案名稱的項目

填寫圖像或游標檔案名稱的項目，即使寫在 ghost 端，也會先在 shell 資料夾中尋找檔案，再搜尋 `ghost/master`。因此，也可以在 ghost 端寫入 `mousecursor.hand,hand.cur`，然後只在使用特殊游標的 shell 資料夾中放置另一個 `hand.cur`。

## 與 surfaces.txt 的關係

`balloon.offsetx` 和 `balloon.offsety` 也可以在 [surfaces.txt](../../shell-surfaces/surface-brace/sakura.balloon.offsetx.md) 中依 surface 指定。顯示該 surface 期間，`surfaces.txt` 的指定優先於兩邊的 `descript.txt`。
