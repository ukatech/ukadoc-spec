# 關於按鍵指派

將鍵盤按鍵指派給遊戲控制器的按鈕或軸，並以[遊戲控制器事件](../../shiori-event/gamepad/index.md)接收按下與放開的機制。<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) 只在按下的瞬間通知，無法得知何時放開，且會混入按住時的自動重複。使用按鍵指派時，按下（`OnGamepadButtonDown`）與放開（`OnGamepadButtonUp`）一定會成對送達，按住時不會重複，也能以狀態取得多個按鍵同時按下的情況。使用與實體遊戲控制器相同的處理函式，即可實作鍵盤即時操作。<br />
\[2.9.45\] 導入。

## 虛擬遊戲控制器

指派按鍵的操作會以控制器索引 `4` 的**虛擬遊戲控制器**操作送達（實體控制器為0～3）。各事件末尾的 Reference 會以 `keyboard` 表示輸入來源（實體控制器為 `xinput`）。

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`、Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`、Reference1 = [按鈕名稱](../../shiori-event/gamepad/caption_gamepad_button.md)、Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`、Reference1 = [軸名稱](../../shiori-event/gamepad/caption_gamepad_axis.md)、Reference2 = 原始值、Reference3 = 正規化值、Reference4 = `keyboard`

`OnGamepadConnected` 在該 ghost 指派第一個按鍵時發生。`OnGamepadDisconnected` 在移除最後一個指派時（使用 [`\![gamepad,keyunassign]`](bang-gamepad-keyunassign.md) 或 [`\![gamepad,keyclear]`](bang-gamepad-keyclear.md)）發生。兩者都不是在執行標籤期間發生，而是在執行後稍有延遲才發生。

## 使用方式

由 ghost 註冊指派。**只有註冊指派的 ghost** 會收到按鍵事件。未註冊的 ghost 一切維持原狀（`OnKeyPress` 也照常送達）。<br />
建議在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md)（每次載入 SHIORI 時發生，重新載入時也會發生）的回應中註冊。`OnInitialize` 是 NOTIFY，因此不會播放 `Value`，但 `\![gamepad,keyassign]` 等標籤即使在 NOTIFY 中也能執行，因此透過 [ValueNotify 標頭](../../../spec/shiori3/response.md)回傳即可執行。也可以寫在 `OnBoot` 等一般事件的回應腳本中，但重新載入 SHIORI 時不會發生 `OnBoot`，因此若要在重新載入後重新註冊，請在 `OnInitialize` 中註冊。

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

在 YAYA 中，於 `OnInitialize` 內將值指派給變數 `res_valuenotify`，便會以 ValueNotify 標頭回傳（其他 SHIORI 的輸出方式請參閱各 SHIORI 的規格）。

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- 指派是每次啟動 ghost（SHIORI）時的狀態，不會儲存。解除載入 SHIORI（結束或切換 ghost、重新載入 SHIORI）時會全部清除，因此每次啟動及重新載入時都要重新註冊。
- 切換 shell 或 balloon、執行 `\![reload,shell]` 時不會清除。
- 從外部送來的腳本（如未獲授權的 SSTP）中的 `\![gamepad,...]` 會被忽略。
- 在載入 ghost 期間（如 `OnInitialize`）註冊指派所產生的 `OnGamepadConnected`，會在 ghost 可用後稍候送達（最多約5秒）。
- 設定畫面等供使用者選擇按鍵的畫面，由 ghost 自行提供。SSP 不會變更指派。

## 送達範圍

- 輸入來源僅限 SSP 位於前景時的按鍵輸入。使用其他應用程式時的按鍵不會送達（SSP 不會持續監控鍵盤）。
- 指派了按鍵的 ghost，**無論按下該按鍵的視窗屬於哪個 ghost**，都會依照各自的指派接收事件（不限於接收按鍵輸入的視窗所屬的 ghost）。若多個 ghost 指派了相同按鍵，所有 ghost 都會收到。
- 實體遊戲控制器的事件與以往相同，會送達所有 ghost。

### 為何需要焦點

即使 SSP 不在前景，實體遊戲控制器的事件也會送達。鍵盤按鍵指派僅在前景的 SSP ghost 視窗收到按鍵輸入時作用，使用其他應用程式時不會作用。這是刻意的設計，無法透過 ghost 或使用者的設定變更。

!!! note "設計理念"
    - 鍵盤與遊戲控制器不同，是所有應用程式共用的輸入裝置。若讓 SSP 能擷取在其他應用程式中輸入的按鍵，就等同於鍵盤側錄程式，SSP 的 ghost 將能看到密碼及訊息的輸入內容。
    - ghost 是由第三方製作的程式，也能進行通訊。在可用 ghost 標籤決定按鍵指派的機制下，若允許沒有焦點時的輸入，只要指派所有英文字母鍵，就能將輸入內容傳送到外部。僅憑 ghost 的宣告無法確保安全。
    - 即使能擷取按鍵，按鍵也會送達前景應用程式。即使在背景擷取 `W` `A` `S` `D`，這些字元仍會輸入到前景應用程式，因此在背景以字元鍵操作並不實用。
    - 因此，SSP 不會監控鍵盤（使用 OS 掛鉤或持續讀取按鍵狀態），只使用送達 SSP 視窗的按鍵輸入。只要任一 ghost 視窗有焦點，指派了按鍵的 ghost 就能收到在任何 ghost 視窗中按下的按鍵。

    若要在背景操作，請使用實體遊戲控制器。

## 按下與放開

- 按住期間不會因自動重複而重複觸發按下事件。
- 將多個按鍵指派給同一個按鈕時，只要有任一按鍵被按下就視為按下中，全部放開後才視為放開。軸的同一側有多個按鍵時也同樣處理。
- 按住期間，若 SSP 無法收到按鍵放開的訊號，SSP 會視為放開，並觸發 `OnGamepadButtonUp` / `OnGamepadAxisMove`（歸零）。有以下情況。
  - SSP 變成非作用中（切換至其他應用程式）。
  - 焦點移至 SSP 的其他視窗（設定畫面等不接收按鍵輸入的視窗），並在該視窗放開原本按住的按鍵。
  - 移除按住中的按鍵指派。
  - ghost 進入快取（指派仍會保留）。
- 但在解除載入 SHIORI 時，不會觸發放開事件或 `OnGamepadDisconnected`，而是直接捨棄。

## 軸

- 搖桿的 `-` 側按鍵與 `+` 側按鍵須分別指派。數值只有 `-32767` / `0` / `32767` 三種（正規化值為 `-1.0` / `0.0` / `1.0`），不會平滑變化。同時按下兩側的按鍵時為 `0`。
- 扳機按住時為 `255`（正規化值 `1.0`），放開時為 `0`。
- 只有數值變更時才會觸發 `OnGamepadAxisMove`（包含歸零）。不會正規化斜向輸入（`W`+`D` 的長度會變為1.41倍），需要時請由 ghost 處理。

## 與 OnKeyPress 的關係

- **ghost 自行指派的按鍵將不再對該 ghost 送達 `OnKeyPress`。** 這是為了避免重複反應的規格，移除指派後即會恢復原狀。
- 指派的按鍵優先於 SSP 的其他按鍵操作。若指派 `Enter` 或方向鍵，該 ghost 的 balloon 選項將無法使用對應的按鍵操作（`Enter`、`Ctrl`+方向鍵）。若指派 `Shift`，區域選取模式的 `Shift` 將無法作用。
- 指派的按鍵若與加速鍵（設定中的 `Talk.SpeedUpKey`，預設為 `Ctrl`）重疊，該 ghost 腳本的快轉功能便無法作用。指派 `control` 時會涵蓋左右兩個 `Ctrl`；即使只指派 `control-left`，若加速鍵是不區分左右的 `Ctrl`，快轉功能也會停止作用。

## 無法指派的按鍵

以下按鍵無法指派（指定這些按鍵的標籤會被忽略；`keyassign` 會在錯誤記錄中記錄警告）。

- `alt`、`alt-left`、`alt-right`（會與系統選單衝突）
- `f10`、`f11`（`f11` 用於切換全螢幕）
- `printscreen`
- Windows 鍵、應用程式鍵（選單鍵）等未列於[按鍵名稱清單](../../shiori-event/other/caption_keyname.md)的按鍵

`escape` 可以指派，但在全螢幕顯示時會用於退出全螢幕，不會作為指派的按鍵送達。

## 注意事項

- **日文輸入法（IME）開啟期間，字元鍵輸入不會產生遊戲控制器事件。** 由於 IME 會先接收字元鍵，應用程式只能收到虛擬按鍵碼229（`VK_PROCESSKEY`），因此即使指派 `W` `A` `S` `D` 等字元鍵也不會作用（`OnKeyPress` 也相同）。若 ghost 希望使用者像玩遊戲一樣以字元鍵操作，建議提示使用者關閉 IME 後再操作。功能鍵、方向鍵、`Space`、`Shift` 等不輸入字元的按鍵，在 IME 開啟時仍可能送達。
- 能正確取得多少個同時按下的按鍵，取決於鍵盤規格（部分機型會漏掉特定組合）。
- 若操作按鍵時出現 Windows「相黏鍵功能」（按 `Shift` 5次）等無障礙功能提示，前景視窗會切換，按住的按鍵將被視為已放開。
- 同時支援實體遊戲控制器時，可依 Reference0（實體為0～3，虛擬為4）或末尾的 Reference（`xinput` 或 `keyboard`）區分輸入來源。
