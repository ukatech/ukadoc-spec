# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** 遊戲手把指令

將鍵盤按鍵指派給虛擬遊戲手把（手把索引 4）的按鈕或軸。指派按鍵的按下與放開會以 `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` 的形式，只傳送給此 ghost。整體機制請參閱[按鍵指派說明](notes_gamepad_keyassign.md)。<br />
只有在 SSP 中執行的任一 ghost 位於前景（擁有焦點）時，傳送到 ghost 視窗的按鍵輸入才會被處理。指派的按鍵將不再向該 ghost 傳送 `OnKeyPress`。<br />
再次指定相同按鍵時，會取代指派目標（若按鍵正按下，則放開原指派目標，並按下新指派目標）。<br />
此狀態僅在 ghost（SHIORI）每次啟動期間有效，不會儲存。由於 SHIORI 解除載入時會清除，因此須在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) 的回應（因為是 NOTIFY，使用 [ValueNotify 標頭](../../../spec/shiori3/response.md)）等處每次註冊。此標籤也可在 NOTIFY 中執行。未經授權的 SSTP（從外部傳送的腳本）不會執行此標籤。<br />
指定不正確時（未知的按鍵名稱或指派目標、無法指派的按鍵、方向指定不符的軸），不會執行任何操作，並在錯誤日誌中記錄警告。

- **按鍵名稱**: 按鍵的名稱。[按鍵名稱一覽](../../shiori-event/other/caption_keyname.md)中的名稱（如 `w` `space` `return` `f5` `shift-left`，不區分大小寫），或 `vk:` 後接十進位虛擬按鍵代碼（`vk:96` 是數字鍵盤的 `0`）。
  - 當兩個按鍵具有相同名稱時，例如數字列與數字鍵盤的 `0`～`9`，或主鍵盤與數字鍵盤的 `-` `.` `/`，會指派給**兩者**。若只要指派其中一個，請使用 `vk:` 指定。
  - `shift` / `control` 對左右兩側的按鍵都會反應。`shift-left` / `shift-right` / `control-left` / `control-right` 則只對指定側反應。兩者皆有指派時，指定左右側的指派優先。
  - 無法指派的按鍵請參閱[按鍵指派說明](notes_gamepad_keyassign.md#割り当てできないキー)。
- **指派目標**: 以下其中之一。不區分大小寫。
  - [按鈕名稱](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`。按住按鍵期間視為按鈕按下。
  - 搖桿的軸與方向: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`。末尾的 `+` / `-` 表示按下該按鍵時軸移動的方向（分別指派 `-` 側和 `+` 側的按鍵）。省略方向會發生錯誤。
  - 扳機的軸: `LeftTrigger` `RightTrigger`（按住按鍵期間為最大值；`+` 可加可不加，`-` 則會發生錯誤）。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

將 `W` `A` `S` `D` 指派給左搖桿，`Space` 指派給 `A` 按鈕，左側 `Shift` 指派給 `B` 按鈕。若也要將方向鍵指派給相同方向，請將 `up` `down` `left` `right` 加入相同的指派目標（可將多個按鍵指派給同一目標）。

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

只將數字鍵盤的 `0` 指派給 `X` 按鈕（不指派數字列的 `0`）。
