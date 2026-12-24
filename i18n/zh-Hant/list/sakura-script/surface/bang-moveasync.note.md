# 關於 `\![move]`、`\![moveasync]`

將角色視窗移動至指定位置。兩個標籤的差異僅在於是否等待移動結束，參數相同。

- **`\![move]`**: 腳本會停止，直到移動結束（同步）。
- **`\![moveasync]`**: 移動的同時繼續執行腳本（非同步）。可用 `\![moveasync,cancel]` 中途停止移動。

`\![move,--X=X座標,--Y=Y座標,--time=移動時間,--base=基準,--base-offset=基準の中の点,--move-offset=サーフェスの中の点,--option=オプション,--event=ID,--ease=緩急]`

所有參數都可省略，順序也不受限制。名稱不區分大小寫（也可寫成 `--x=10`）。SSP 2.3.85 之前的寫法請參閱[舊規格的寫法](bang-moveasync.note.md#旧仕様の書き方)。

## 常用寫法

| 目的 | 寫法 |
|---|---|
| 從目前位置向右移動 100 像素 | `\![move,--X=100,--time=500,--base=me]` |
| 移動至畫面左邊緣（高度不變） | `\![move,--X=0,--time=500]` |
| 移動至畫面右邊緣（高度不變） | `\![move,--X=0,--time=500,--base-offset=right.top,--move-offset=right.top]` |
| 將搭檔側移動至本體側的左邊（高度不變） | `\1\![move,--X=0,--time=500,--base=0,--base-offset=left.top,--move-offset=right.top]` |
| 移動至畫面中央 | `\![move,--X=0,--Y=0,--time=500,--base-offset=center.center,--move-offset=center.center]` |

## 位置的決定方式

依下列順序決定。

1. 將 `--base=` 選擇的基準中，以 `--base-offset=` 選擇的點設為原點。
2. 從原點移動 `--X=`、`--Y=` 指定的距離。X 向右、Y 向下為正，向左和向上則使用負值。
3. 將要移動的 surface 中，以 `--move-offset=` 選擇的點對齊移動後的位置。

![將 surface 的左上角對齊從工作區域左下角向右 80 像素、向上 400 像素的點](../../../assets/image/move-position.svg)

省略 `--X=` 或 `--Y=` 的方向不會移動。`0` 表示「對齊原點」，因此與省略不同。

!!! note "註"
    以 `\![set,alignmenttodesktop]` 等方式吸附在畫面邊緣的角色，不會沿吸附的方向移動（吸附於上方或下方時為垂直方向，吸附於左方或右方時為水平方向）。[預設設定](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md)為吸附於下方，因此若要垂直移動，請先執行 [`\![set,alignmenttodesktop,free]`](bang-set-alignmenttodesktop-free.md)。

## 參數

| 參數 | 省略時 | 內容 |
|---|---|---|
| `--X=`、`--Y=` | `fix` | 與原點的距離（像素）。也可指定負值。若為 `fix` 等非數值，則不會沿該方向移動 |
| `--time=` | `0` | 移動所需時間（毫秒）。若為 `0` 則瞬間移動 |
| `--base=` | `screen` | [基準](bang-moveasync.note.md#基準の選び方)。可指定畫面或角色 |
| `--base-offset=` | `left.top` | 基準中作為原點的[點](bang-moveasync.note.md#点の選び方) |
| `--move-offset=` | `left.top` | 要移動的 surface 中用來對齊的[點](bang-moveasync.note.md#点の選び方) |
| `--option=` | 無 | [選項](bang-moveasync.note.md#オプションの種類)。可指定多個 |
| `--event=` | 無（不會發生事件） | 移動[完成事件](bang-moveasync.note.md#完了イベント)的 ID。`--async=` 也有相同作用。\[2.9.45\] |
| `--ease=` | `linear` | 移動的[緩動方式](bang-moveasync.note.md#緩急)。\[2.9.45\] |

## 基準的選擇方式

在 `--base=` 中指定下列其中一項。

- **screen**: 角色目前所在螢幕的工作區域（排除工作列等的部分）。省略時使用此值。
- **primaryscreen**: 主要螢幕的工作區域。
- **me**: 要移動的角色本身目前的位置。想以相對於目前位置的移動量指定時使用。
- **編號**: 以 `0`、`1` 等編號指定的 scope（`\0`、`\1`、`\p[2]` 等的數字）的角色。
- **本體側名稱/編號**: 以本體側名稱（`\0` 的名稱）指定的其他 ghost 中，該編號的 scope 的角色。
- **global**: 系統座標。原點固定為 `0,0`（在 Windows 中為主要螢幕的左上角），不使用 `--base-offset=` 的指定值。

![基準的 4 種指定方式。藍色圓點為省略 --base-offset= 時的原點（基準的左上角）](../../../assets/image/move-base.svg)

## 點的選擇方式

`--base-offset=` 和 `--move-offset=` 都以 `X基準.Y基準` 的形式選擇矩形內的點。surface 的矩形也包含圖片的透明部分。

- **X基準**: `left`（左邊緣）、`center`（中央）、`right`（右邊緣）、`base`（基準位置）
- **Y基準**: `top`（上邊緣）、`center`（中央）、`bottom`（下邊緣）、`base`（基準位置）

`base` 是由 surfaces.txt 的 [point.basepos](../../../descript/shell-surfaces/surface-brace/point.basepos.x.md) 決定的角色基準位置。以畫面為基準時（`screen`、`primaryscreen`），與 `center` 相同。

![以 left、center、right 和 top、center、bottom 的組合選擇 9 個點，以 base 選擇基準位置](../../../assets/image/move-point.svg)

即使 `--X=`、`--Y=` 相同，放置位置仍會依 `--move-offset=` 而改變。

![放置時，--move-offset= 選擇的 surface 中的點會與同一個點重合](../../../assets/image/move-offset.svg)

## 選項種類

在 `--option=` 中指定。指定多個選項時，重複使用 `--option=`。

- **ignore-sticky-window**: 忽略透過 [`\![set,sticky-window]`](bang-set-sticky-window-ID-ID.md) 設定的連動，單獨移動。省略時，連動的角色也會一起移動。
- **force-overlap-events**: 僅在此移動進行期間，即使使用者設定（ghost.nomikire、ghost.nokasanari）停用了事件，仍會針對正在移動的 ghost 觸發 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)（`#kasanari`、`#mikire` 的自動播放和屬性仍遵循設定）。移動結束後恢復遵循設定。省略時遵循使用者設定。\[2.9.45\]

## 完成事件

以 `--event=` 指定 ID 時，移動結束後會發生 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)。若 ID 以 `On` 開頭，則使用該 ID 作為事件名稱。\[2.9.45\]

也可用於 `\![move]`，此時腳本會在事件處理結束後恢復執行（不會播放回應的腳本）。

## 緩動方式

在 `--ease=` 中指定下列其中一項。

- **linear**: 等速。省略時使用此值。
- **in**: 加速（逐漸變快）。
- **out**: 減速（逐漸變慢）。
- **inout**: 加速後減速。

![--ease= 的 4 種移動方式。linear 為等速、in 為加速、out 為減速、inout 為加速後減速](../../../assets/image/move-ease.svg)

## 移動期間的超出畫面與重疊

`\![move]`、`\![moveasync]` 執行期間，約每 100 毫秒判定一次超出畫面及重疊事件（如 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)）（未移動時約每 2 秒判定一次）。可在回應腳本中使用 `\![moveasync,cancel]` 停止移動。停止位置會因判定週期而有所偏差。\[2.9.45\]

即使腳本因同步的 `\![move]` 而暫停，這些事件仍會發生，回應腳本也會與一般事件相同地播放（正在播放的腳本會被中斷）。若要在移動期間繼續執行腳本，請使用 `\![moveasync]`。

## 舊規格的寫法

SSP 2.3.84 以前的版本以以下順序排列參數。目前的 SSP 也支援此寫法。

`\![move,X座標,Y座標,移動時間,基準,基準の中の点,サーフェスの中の点]`

- 從移動時間開始的參數可由後往前依序省略。省略時的值與具名寫法相同。
- 無法使用 `--option=`、`--event=`、`--ease=`。
- 若與具名參數混用，依順序指定的參數會全部被忽略。

以下兩種寫法的意思相同。

```sakurascript
\![move,80,-400,2500,screen,left.bottom,left.top]
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]
```
