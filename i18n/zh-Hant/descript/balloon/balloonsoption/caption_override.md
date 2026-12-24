# 透過個別指定覆寫

## 運作方式

寫在 balloon 的 `descript.txt` 中的設定會成為所有圖片共用的設定。若在 `balloons0s.txt` 這類個別指定檔案中寫入相同項目，只會在顯示對應圖片時覆寫 `descript.txt` 的設定。其概念與用 shell 覆寫 ghost 設定的 [shell 覆寫](../../shell/descript-txt/caption_override.md)相同。

SSP 會對每張圖片依序疊加預設值、`descript.txt`、個別指定檔案的設定。疊加的單位是項目，而非檔案。個別指定中未寫入的項目會保留 `descript.txt` 的值。

![依序疊加預設值、descript.txt、balloons2s.txt，並使用各項目最上層的值。兩者皆有的 origin.y 使用個別指定的值，只有 descript.txt 有的 origin.x 使用 descript.txt 的值，兩者皆無的 arrow0.y 則使用預設值](../../../assets/image/balloon-override-layer.svg)

上圖的設定如下。

descript.txt（僅列出相關行）

```
origin.x,20
origin.y,20
```

balloons2s.txt（僅列出相關行）

```
font.height,10
origin.y,40
```

由於 `origin.x` 和 `origin.y` 是不同項目，即使個別指定中只寫入 `origin.y`，`origin.x` 仍會維持 `descript.txt` 中的 20。

## 個別指定的作用範圍

個別指定檔案只對名稱對應的一張圖片生效，不會套用到其他編號或其他角色的圖片。

| 檔案 | 生效的圖片 |
|---|---|
| `balloons0s.txt` | `balloons0.png`（主角色側） |
| `balloonk0s.txt` | `balloonk0.png`（搭檔側） |
| `balloonp2def0s.txt` | `balloonp2def0.png`（`\p[2]`） |
| `balloonc0s.txt` | `balloonc0.png`（輸入框） |

若要同時變更朝左的 `balloons0.png` 和朝右的 `balloons1.png`，請分別寫入 `balloons0s.txt` 和 `balloons1s.txt`。<br />
沒有搭檔側圖片的 balloon，搭檔側也會使用主角色側的圖片及其個別指定。

## 應寫在哪裡

所有圖片共用的值建議寫在 `descript.txt`，依圖片內容或大小而異的值則寫在個別指定中。

寫在 `descript.txt` 中的負座標會依各圖片的大小，從各自的右邊緣或下邊緣起算。即使圖片大小不同，只要與邊緣的距離相同，就不需要在個別指定中重新設定。

## 個別指定中不能使用的項目

以下項目是整個 balloon 的設定，即使寫在個別指定中也不會使用。請寫在 `descript.txt` 中。

- `name` `type` `craftman` `craftmanw` `craftmanurl` `id` `homeurl` `readme` `recommended.ghost` 等表示 balloon 資訊的項目
- [dpi](../descript-txt/dpi.md)
- [cursor](../descript-txt/cursor.md)（`mousecursor`）與 `mousecursor.*`。決定選項外觀的 `cursor.*`，例如 `cursor.style`，也可以寫在個別指定中
- [use_self_alpha](../descript-txt/use_self_alpha.md) [use_input_alpha](../descript-txt/use_input_alpha.md) [paint_transparent_region_black](../descript-txt/paint_transparent_region_black.md) [overlay_outside_balloon](../descript-txt/overlay_outside_balloon.md)

## 容易出錯的地方

### 使用其他項目值的項目

省略時會使用 `font.color` 或 `font.name` 的值的項目中，以下項目的值會在讀完 `descript.txt` 時確定。即使在個別指定中變更 `font.color` 或 `font.name`，這些項目也不會改變。若要變更，也必須將該項目寫在個別指定中。

| 在個別指定中變更的項目 | 不會一併變更的項目 |
|---|---|
| `font.color.*` | [number.font.color](../descript-txt/number.font.color.r.md) [communicatebox.font.color](../descript-txt/communicatebox.font.color.r.md) |
| `font.name` | [number.font.name](../descript-txt/number.font.name.md) [sstpmessage.font.name](../descript-txt/sstpmessage.font.name.md) [communicatebox.font.name](../descript-txt/communicatebox.font.name.md) |
| `font.height` `font.bold` 等顏色以外的 `font.*` | [disable.font](../descript-txt/disable.font.md) 的相同項目 |

### 顏色

r、g、b 也是各自獨立的項目，因此可以在個別指定中只變更 `descript.txt` 所設顏色的其中一個分量。若要在個別指定中首次設定 `descript.txt` 中未指定的顏色，請[將 r、g、b 三者一起寫入](../descript-txt/introduction_descript.txt.md#色の既定値)。

### 直排

即使只在個別指定中將 [vertical](../descript-txt/vertical.md) 設為 1，[位置的預設值](../descript-txt/introduction_descript.txt.md#位置の既定値)也不會切換為直排用設定，而會維持橫排用設定。請同時將 `origin` `validrect` `arrow0` `arrow1` 等位置寫在個別指定中。

### 固定於中央

若在 `descript.txt` 的 [windowposition.x](../descript-txt/windowposition.x.md) 中寫入 `center` `top` `bottom`，即使在個別指定中寫入數值，也不會解除固定於中央的設定。若只想將部分圖片固定於中央，請在 `descript.txt` 中寫入數值，並在要固定的圖片個別指定中寫入 `center` 等值。

### 圖片檔名

[arrow.filename](arrow.filename.md) 等 `*.filename` 不會將 `descript.txt` 中的名稱繼承至個別指定。若未寫在個別指定中，會以各圖片的預設名稱尋找（搭檔側為 `arrowk` 等）。找不到該圖片時，才會使用 `descript.txt` 中指定名稱的圖片。

### 多行輸入框

`balloonc5.png` 的 `communicatebox.x` `y` `width` `height` 不會繼承 `descript.txt` 的值。請參閱 [balloons\*s.txt/balloonk\*s.txt](balloons-s-txt-balloonk-s-txt.md)。

### 停止覆寫並還原預設值

無法透過個別指定將 `descript.txt` 的設定還原為「未設定」的狀態。若要還原預設值，請在個別指定中寫入與預設值相同的值。
