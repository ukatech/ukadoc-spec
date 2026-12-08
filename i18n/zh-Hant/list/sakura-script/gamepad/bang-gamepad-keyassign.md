# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** 遊戲控制器指令

將鍵盤按鍵指派給虛擬遊戲控制器（控制器索引 4）的按鈕或軸。指派按鍵的按下與放開事件會以 `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` 的形式，只傳送給此 ghost。整體機制請參閱[按鍵指派說明](notes_gamepad_keyassign.md)。<br />
再次指定相同按鍵時，會取代指派目標（若按鍵正被按下，則會放開舊指派目標，並按下新指派目標）。<br />
此狀態僅在 ghost（SHIORI）每次啟動期間有效，不會儲存。由於 SHIORI 解除載入時會清除，請每次都在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) 的回應（因為是 NOTIFY，使用 [ValueNotify 標頭](../../../spec/shiori3/response.md)）等處註冊。此標籤也能在 NOTIFY 中執行。未獲授權的 SSTP（從外部傳送的腳本）不會執行此標籤。<br />
指定不正確時（未知的按鍵名稱或指派目標、無法指派的按鍵、軸的方向指定不符），不會執行任何動作，並會在錯誤記錄中記錄警告。

- **按鍵名稱**: 按鍵的名稱。可使用[按鍵名稱一覽](../../shiori-event/other/caption_keyname.md)中的名稱（如 `w` `space` `return` `f5` `shift-left`，不區分大小寫），或在 `vk:` 後接十進位虛擬按鍵碼（`vk:96` 是數字鍵盤的 `0`）。
  - 當兩個按鍵具有相同名稱時，例如數字列與數字鍵盤的 `0`～`9`，或主鍵盤與數字鍵盤的 `-` `.` `/`，會**同時**指派給兩者。若只要指派其中一個，請使用 `vk:` 指定。
  - `shift` / `control` 會對左右兩側的按鍵都做出反應。`shift-left` / `shift-right` / `control-left` / `control-right` 則只對指定側做出反應。兩者都已指派時，優先使用指定左右側的指派。
  - 無法指派的按鍵請參閱[按鍵指派說明](notes_gamepad_keyassign.md#割り当てできないキー)。
- **指派目標**: 下列其中一項。不區分大小寫。
  - [按鈕名稱](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`。按住按鍵期間，按鈕處於按下狀態。
  - 搖桿的軸與方向: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`。末尾的 `+` / `-` 表示按下該按鍵時軸移動的方向（分別指派 `-` 側與 `+` 側的按鍵）。省略方向會發生錯誤。
  - 扳機的軸: `LeftTrigger` `RightTrigger`（按住按鍵期間為最大值。`+` 可加可不加，`-` 則會發生錯誤）。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

將 `W` `A` `S` `D` 指派給左搖桿，將 `Space` 指派給 `A` 按鈕，將左側 `Shift` 指派給 `B` 按鈕。若也想將方向鍵指派到相同方向，請將 `up` `down` `left` `right` 加入相同的指派目標（可將多個按鍵指派給同一目標）。

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

只將數字鍵盤的 `0` 指派給 `X` 按鈕（不指派數字列的 `0`）。
