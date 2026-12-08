# 關於按鍵指派

將鍵盤按鍵指派給遊戲手把的按鈕或軸，並以[遊戲手把事件](../../shiori-event/gamepad/index.md)接收按下與放開的機制。<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) 只在按下的瞬間通知，無法得知按鍵何時放開，且會混入長按時的自動重複。使用按鍵指派時，按下（`OnGamepadButtonDown`）與放開（`OnGamepadButtonUp`）必定成對送達，長按不會重複觸發，也能取得多個按鍵同時按下的狀態。使用與實體遊戲手把相同的處理常式，即可實作鍵盤即時操作。<br />
\[2.9.45\] 起導入。

## 虛擬遊戲手把

指派按鍵的操作會作為手把索引 `4` 的**虛擬遊戲手把**操作送達（實體手把為 0～3）。各事件末尾的 Reference 會以 `keyboard` 表示輸入來源（實體手把為 `xinput`）。

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`、Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`、Reference1 = [按鈕名稱](../../shiori-event/gamepad/caption_gamepad_button.md)、Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`、Reference1 = [軸名稱](../../shiori-event/gamepad/caption_gamepad_axis.md)、Reference2 = 原始值、Reference3 = 正規化值、Reference4 = `keyboard`

`OnGamepadConnected` 會在該 ghost 指派第一個按鍵時發生。`OnGamepadDisconnected` 會在解除最後一個指派時（使用 [ `\![gamepad,keyunassign]` ](bang-gamepad-keyunassign.md) 或 [ `\![gamepad,keyclear]` ](bang-gamepad-keyclear.md)）發生。兩者都不會在標籤執行期間發生，而是會在執行後稍有延遲才發生。

## 使用方式

由 ghost 註冊指派。**只有註冊指派的 ghost** 會收到按鍵事件。未註冊的 ghost 維持原有行為，不受影響（`OnKeyPress` 也會照常送達）。<br />
建議在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md)（每次載入 SHIORI 時都會發生，重新載入時也一樣）的回應中註冊。`OnInitialize` 是 NOTIFY，因此不會播放 `Value`，但 `\![gamepad,keyassign]` 等標籤即使在 NOTIFY 中也能執行，因此透過 [ValueNotify 標頭](../../../spec/shiori3/response.md)回傳即可執行。也可以寫在 `OnBoot` 等一般事件的回應腳本中，但重新載入 SHIORI 時不會發生 `OnBoot`，因此若要在重新載入後也重新註冊，應在 `OnInitialize` 中註冊。

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

在 YAYA 中，於 `OnInitialize` 內賦值給變數 `res_valuenotify`，即可作為 ValueNotify 標頭回傳（其他 SHIORI 的回傳方式請參閱各 SHIORI 的規格）。

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- 指派是每次啟動 ghost（SHIORI）時的狀態，不會儲存。解除載入 SHIORI（結束或切換 ghost、重新載入 SHIORI）時會全部清除，因此每次啟動及重新載入時都要重新註冊。
- 切換 shell 或 balloon，以及執行 `\![reload,shell]` 時不會清除。
- 從外部送來的腳本（例如未經授權的 SSTP）中的 `\![gamepad,...]` 會被忽略。
- 在載入 ghost 途中（如 `OnInitialize`）註冊指派而產生的 `OnGamepadConnected`，會等到 ghost 可用後稍有延遲才送達（最多約 5 秒）。
- 供使用者選擇按鍵的設定畫面等介面，由 ghost 自行提供。SSP 不會變更指派。

## 送達範圍

- 輸入來源僅限於 SSP 中執行的任一 ghost 位於前景（具有焦點）時，送達 ghost 視窗的按鍵輸入。使用其他應用程式時的按鍵不會送達（SSP 不會持續監控鍵盤）。
- 指派按鍵的 ghost，**無論按下該鍵的視窗屬於哪個 ghost**，都會依各自的指派收到事件（不限於接收按鍵輸入的視窗所屬的 ghost）。若多個 ghost 指派了相同按鍵，所有 ghost 都會收到事件。
- 實體遊戲手把的事件與以往一樣，會送達所有 ghost。

### 需要焦點的原因

實體遊戲手把的事件即使 SSP 不在前景也會送達。鍵盤按鍵指派則只在按鍵輸入送達前景中 SSP 的 ghost 視窗時生效，使用其他應用程式時不會生效。這是刻意的設計，無論透過 ghost 設定或使用者設定都無法變更。

!!! note "設計理念"
    - 鍵盤與遊戲手把不同，是所有應用程式共用的輸入裝置。若讓 SSP 能擷取在其他應用程式中輸入的按鍵，就等同於鍵盤側錄程式，SSP 的 ghost 將能看到輸入的密碼和訊息。
    - ghost 是由第三方製作的程式，也能進行通訊。在可透過 ghost 標籤決定按鍵指派的機制中，若允許沒有焦點時的輸入，只要指派所有英文字母鍵，就能將輸入內容傳送到外部。光靠 ghost 的宣告無法確保安全。
    - 即使能擷取，按鍵也會送達前景應用程式。即使在背景擷取 `W` `A` `S` `D`，這些字元仍會輸入前景應用程式，因此使用字元鍵進行背景操作並不實用。
    - 因此，SSP 不會監控鍵盤（使用 OS 掛勾或持續讀取按鍵狀態），而只使用送達 SSP 視窗的按鍵輸入。只要任一 ghost 視窗具有焦點，指派按鍵的 ghost 就會收到事件，不論按鍵是在何者的視窗中按下。

    若要在背景操作，請使用實體遊戲手把。

## 按下與放開

- 按住期間不會因自動重複而反覆觸發按下事件。
- 將多個按鍵指派給同一個按鈕時，只要其中任一鍵按下就視為按下中，全部放開時才視為放開。若同一側的軸有多個按鍵，也會以相同方式處理。
- 按鍵按下期間，若發生按鍵放開訊號無法送達 SSP 的情況，SSP 會將其視為放開，並觸發 `OnGamepadButtonUp` / `OnGamepadAxisMove`（歸零）。包括下列情況。
  - SSP 變為非作用中（切換至其他應用程式）。
  - 焦點移至 SSP 的其他視窗（如設定畫面等不接收按鍵輸入的視窗），並在該處放開按住的按鍵。
  - 解除按下中按鍵的指派。
  - ghost 進入快取（指派會保留）。
- 但解除載入 SHIORI 時，會直接捨棄，不觸發放開事件或 `OnGamepadDisconnected`。

## 軸

- 搖桿的 `-` 側與 `+` 側按鍵分別指派。值只有 `-32767` / `0` / `32767` 三種（正規化值為 `-1.0` / `0.0` / `1.0`），不會平滑變化。同時按下兩側的按鍵時為 `0`。
- 扳機鍵按住時為 `255`（正規化值為 `1.0`），放開時為 `0`。
- 只有值變更時才會觸發 `OnGamepadAxisMove`（包含歸零）。不會對斜向輸入進行正規化（`W`+`D` 的長度會變成 1.41 倍），如有需要，請由 ghost 處理。

## 與 OnKeyPress 的關係

- **自行指派的按鍵將不再對該 ghost 送達 `OnKeyPress`。** 這是為避免重複反應而設計，解除指派後會恢復原狀。
- 指派的按鍵優先於 SSP 的其他按鍵操作。指派 `Enter` 或方向鍵後，在該 ghost 中，這些鍵將無法用於 balloon 選項的按鍵操作（`Enter`・`Ctrl`+方向鍵）。指派 `Shift` 後，區域選取模式的 `Shift` 將無法作用。
- 指派與加速鍵（設定中的 `Talk.SpeedUpKey`，預設為 `Ctrl`）重疊的按鍵期間，該 ghost 的腳本快轉功能將無法作用。指派 `control` 時，左右兩個 `Ctrl` 都會成為對象；即使只指派 `control-left`，若加速鍵是未區分左右的 `Ctrl`，快轉功能也會停止作用。

## 無法指派的按鍵

下列按鍵無法指派（指定這些按鍵的標籤會被忽略；`keyassign` 會在錯誤記錄中記錄警告）。

- `alt`・`alt-left`・`alt-right`（會與系統選單衝突）
- `f10`・`f11`（`f11` 用於切換全螢幕）
- `printscreen`
- Windows 鍵、應用程式鍵（選單鍵）等未列於[按鍵名稱一覽](../../shiori-event/other/caption_keyname.md)的按鍵

`escape` 可以指派，但在全螢幕顯示期間會用於退出全螢幕，不會作為指派按鍵送達。

## 注意事項

- **日文輸入法（IME）開啟期間，字元鍵的輸入不會轉換為遊戲手把事件。** 因為 IME 會先接收字元鍵，應用程式只會收到虛擬鍵碼 229（`VK_PROCESSKEY`），所以即使指派 `W` `A` `S` `D` 等字元鍵也不會生效（`OnKeyPress` 也一樣）。若 ghost 要讓使用者像遊戲一樣以字元鍵操作，建議提示使用者關閉 IME 後再操作。功能鍵、方向鍵、`Space`、`Shift` 等不輸入字元的按鍵，即使 IME 開啟也可能送達。
- 能正確偵測多少個同時按下的按鍵取決於鍵盤規格（部分機型會漏掉特定組合）。
- 按鍵操作期間若出現 Windows 的「相黏鍵」（連按 `Shift` 5 次）等無障礙功能提示，前景視窗會切換，按住的按鍵會被視為放開。
- 同時支援實體遊戲手把時，可以透過 Reference0（實體手把為 0～3，虛擬手把為 4）或末尾的 Reference（`xinput` 或 `keyboard`）區分輸入來源。
