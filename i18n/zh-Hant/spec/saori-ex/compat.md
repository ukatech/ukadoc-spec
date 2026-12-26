# 相容模組

SSP 內建了下列常用 SAORI DLL 的相容功能。ghost 載入這些 DLL 時，SSP 不會讀取 DLL，而是改用內建功能（依檔名判定）。<br />
\[SSP 2.9.13\] 這些功能也可從 Direct SSTP 以 DLL 名稱去掉 `.dll` 後的名稱呼叫（例如 `Module: string`）。引數與回傳值和原版 SAORI 相同。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` `freeze` `bln`（`osuwari` 自 \[SSP 2.9.33\] 起支援，`freeze` 與 `bln` 自 \[SSP 2.9.53\] 起支援）

\[SSP 2.9.40\] 可以從 Direct SSTP 透過 [internal_system](internal_system/index.md) 的 [ListModulesCompat](internal_system/internal_system.ListModulesCompat.md) 查詢相容模組名稱，並透過 [ListFunctions](internal_system/internal_system.ListFunctions.md) 查詢命令名稱。

\[SSP 2.9.40\] `dsaudio` 與上述模組不同，載入 DLL 時不會替換為內建功能。只有從 Direct SSTP 以 `Module: dsaudio` 呼叫時才能使用（若 ghost 持有 `dsaudio.dll`，就會讀取真正的 DLL）。

- 由於 Direct SSTP 沒有 `load` / `unload`，每個 ghost 各自保有狀態的模組（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio` / `freeze` / `bln`）會在該 ghost 首次呼叫時準備，並在 ghost 結束時（包括重新載入 SHIORI）捨棄。其狀態不與作為 DLL 載入的模組共用。
- 在沒有 ghost 的情況下呼叫時，依賴 ghost 的處理（`httpc` 的擷取、儲存及 `bg`、`hanayu` 的 `show`、`mciaudio` 的 `load` / `play` / `loop` / `stop`、`dsaudio` 的 `load` / `play`、`bln` 的顯示）會回傳 400（`ghost required`）。
- `houchi` 在載入時才會運作，因此從 Direct SSTP 呼叫不會產生任何效果。
- Direct SSTP 的要求由 SSP 主執行緒處理，因此請在使用 `httpc` 擷取時加上 `bg`（否則擷取期間 SSP 的畫面會停止回應）。

## osuwari \[SSP 2.9.33\]

這是 ukiya 的 `Osuwari.dll` 相容功能。可讓 ghost 的視窗追隨前景視窗、指定視窗或畫面的矩形區域（處理方式與 [`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md) 相同，選項的意義也記載於該頁）。引數與原版相同，為位置引數。

- `START`：從 `Argument1` 起依序為控制對象的 HWND / 追隨對象（`ACTIVE` `FIX` `@タイトル` `#ハンドル`） / 原點（`TL` `TR` `BL` `BR`） / x 偏移量 / y 偏移量 / 更新間隔（毫秒，0 表示 100） / （可省略）選項（`XMOVE` `YMOVE` `NOCLIP` `BACK`，以空格分隔。`BACK` 會讓視窗坐在對象視窗的正後方，原版沒有此選項） / （可省略）無法坐下時的設定（`DESKTOP` `WORKAREA` 與 `CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`，以空格分隔） / （可省略）超出畫面的邊界餘量（`左_上_右_下`）。
  - 省略第 7 個引數以後的引數時，會沿用上一次 `START` 的值。此行為與原版相同。`\![set,alignmenttodesktop,osuwari,…]` 則會在每次呼叫時將省略的選項設為預設值（不會沿用）。
  - 控制對象的 HWND 只能指定由 `OnHWND` 事件（`hwnd`）通知的**該 ghost 的角色視窗**。不會移動其他視窗（找不到時回傳 500）。
- `STOP`：停止 SAORI 設定的坐下行為，並將對齊方式還原為 ghost、shell 的預設值（`descript.txt`）。若 `descript.txt` 的預設值為 osuwari，則會重新以 osuwari 坐下。不會停止由 `\![set,alignmenttodesktop,osuwari,…]` 設定的行為。解除載入 SAORI（包括重新載入 SHIORI）時也會停止。
- 成功時回傳 204，引數不足或無法解析時回傳 400，找不到控制對象的 HWND 時回傳 500（`source window is not exist`）。
- 與原版的差異如下。
  - 視窗的矩形區域以可見邊框測量。
  - 作為基準的畫面是對象視窗所在的螢幕（是否超出畫面則以所有螢幕合併的區域判定）。
  - 不存在原版在指定 `DESKTOP` 時 `side` 一律變成 `TOP` 的問題。
  - 不會坐在最小化或隱藏的視窗上。
  - 不需要在 shell 的 `descript.txt` 中寫入 `seriko.alignmenttodesktop,free`。
- 更名後的 DLL（例如 `osuwari0.dll`）不在相容範圍內，會讀取真正的 DLL。

## freeze \[SSP 2.9.53\]

這是 `freeze.dll` 的相容功能。其他應用程式停止回應時，會觸發 `OnApplicationFreeze` 事件。只要載入即可運作，沒有引數。<br />
在 Direct SSTP 中，以 `EXECUTE` 呼叫一次 `Module: freeze` 即會開始運作，並在 ghost 結束或重新載入 SHIORI 時停止。

- `OnApplicationFreeze`：其他應用程式已停止回應。<br />Reference0：停止回應的視窗標題<br />Reference1：視窗的 HWND（十進位）<br />Reference2：程序 ID（十進位）

與原版的差異如下。

- 原版會從載入它的執行緒所屬視窗中尋找 SSP 視窗，因此若 SHIORI 未在 SSP 的主執行緒上執行，就不會觸發事件。內建功能沒有此限制。
- 是否停止回應依 Windows 的判定（約 5 秒），原版則約為 1 秒。
- 事件對每個程序觸發一次。恢復回應後若再次停止回應，會再次觸發。原版則是每個視窗只觸發一次，不會有第二次。
- 對話播放中等情況會先等待，結束時若仍未回應，才會觸發事件。
- 原版在 `Argument0` 傳入 `freeze` 時不會返回，但內建功能不會執行任何動作，並回傳 200。

## bln（easyballoon） \[SSP 2.9.53\]

相容於 easyballoon 的 `bln.dll`（1.0 fix1）。除了 ghost 的 balloon 之外，另行顯示包含圖片和文字的小型 balloon。balloon 的種類寫在 `bln.txt` 中。

### 引數

- `Argument0`: 寫在 `bln.txt` 中的 balloon 名稱。若為 `clear`，則清除所有顯示中的 balloon（`life,orusuban` 的 balloon 會保留）。
- `Argument1`: 要顯示的腳本。省略或留空時，會清除 `Argument0` 和 `Argument4` 相符的 balloon。若為 `noscript`，則只顯示圖片。
- `Argument2`: （可省略）x 偏移量。加到 `offset.x`。
- `Argument3`: （可省略）y 偏移量。加到 `offset.y`。
- `Argument4`: （可省略）識別 ID。同時顯示多個同名 balloon 時使用。若已有名稱和 ID 相同的 balloon，會先清除再重新顯示。
- `Argument5`: （可省略）已有名稱和 ID 相同的 balloon 時的動作。`1` 會保持顯示並替換腳本，`2` 會保持顯示並將腳本附加到末尾。省略時會重新顯示。

成功時回傳 204，名稱不在 `bln.txt` 中或缺少 `Argument0` 時回傳 400。最多可同時顯示 64 個。

### 腳本

每 50 毫秒顯示一個字元。只能使用下列標籤，其他標籤會直接以文字顯示。

- `\n`: 換行。
- `\w数字`: 等待數字乘以 50 毫秒。數字為 1 位數（省略時為 1）。
- `\_q`: 一次顯示到下一個 `\_q` 為止的內容（若沒有則顯示到末尾）。這段內容中只有 `\n` 會生效，此清單中的其他標籤會被忽略。
- `\b数字`: 往前刪除數字指定數量的字元。數字為 1 位數（省略時為 1）。
- `\c`: 清除所有已顯示的文字。
- `\l`: 回到腳本開頭並重複執行。已顯示的文字不會清除，如有需要可在開頭寫入 `\c`。

### bln.txt

放在與 DLL 相同的資料夾中。透過 Direct SSTP 呼叫時，放在 ghost 的 `master` 資料夾中。字元編碼為 Shift_JIS 或 UTF-8。

從 `[名前]` 行到下一個 `[名前]` 行之前，是一種 balloon 的設定。每行寫入一個 `キー,値`。從行首或空白後的 `//` 到行尾皆為註解。長度單位為圖片原始大小的點數。

| 鍵 | 值 | 省略時 |
|---|---|---|
| `position` | 顯示位置（見下表） | `sakura` |
| `skin` | 圖片檔名。相對路徑以 `bln.txt` 所在的資料夾為基準 | 無（沒有圖片時不會顯示 balloon） |
| `skin.left` `skin.right` | 顯示在角色左側及右側時的圖片。只寫其中一個時，另一側也會使用該圖片。`position` 不是 `sakura` 或 `kero` 時使用 `skin.left` | `skin` 的圖片 |
| `offset.x` `offset.y` | 位置偏移量。`sakura` 和 `kero` 的 `offset.x` 以遠離角色的方向為正 | 0 |
| `offset.random` | 隨機偏移位置的幅度。向左上方向（`sakura` 和 `kero` 的水平方向為接近角色的方向）最多偏移此值 | 0 |
| `disparea.left` `disparea.top` `disparea.right` `disparea.bottom` | 文字顯示範圍。座標以圖片左上角為原點 | 圖片邊緣 |
| `life` | 文字顯示完畢後到消失為止的時間（毫秒）。`auto` 為 16000，`infinitely` 和 0 表示不會自動消失。`orusuban` 見下文 | `auto` |
| `nooverlap` | 為 1 時，ghost 開始下一段對話時消失 | 0 |
| `startdelay` | 圖片顯示後到開始顯示文字的時間（毫秒） | 0 |
| `font.face` | 字型名稱 | `ＭＳ ゴシック` |
| `font.size` | 文字大小 | 12 |
| `font.color` | 文字顏色。`#RRGGBB` | `#000000` |
| `font.bold` | 為 1 時使用粗體 | 0 |
| `clickerase` | 為 1 時，點擊後消失 | 1 |
| `dragmove.horizontal` `dragmove.vertical` | 為 1 時，可分別沿水平及垂直方向拖曳移動。僅在 `clickerase` 為 0 時生效 | 0 |
| `slide.vx` `slide.vy` | 每 50 毫秒的移動量。`sakura` 和 `kero` 的 `slide.vx` 以遠離角色的方向為正 | 0 |
| `slide.autostop` | 停止 `slide` 移動前的時間（毫秒）。0 表示不停止 | 0 |
| `action.method` | 搖動方式。`sinwave`（平滑往返）或 `vibrate`（不規則振動） | 無（不搖動） |
| `action.reference0`～`action.reference3` | `action.method` 的設定（見下表） | 0 |

`position` 的值如下。

| 值 | 位置 |
|---|---|
| `sakura` `kero` | `\0` / `\1` 角色的旁邊。角色位於畫面右半邊時顯示在左側，位於左半邊時顯示在右側 |
| `sakurab` `kerob` | `\0` / `\1` 的 balloon 左上角 |
| `lefttop` `centertop` `righttop` | 畫面上緣的左側、中央、右側 |
| `leftcenter` `center` `rightcenter` | 畫面垂直中央的左側、中央、右側 |
| `leftbottom` `centerbottom` `rightbottom` | 畫面下緣的左側、中央、右側 |

`action.reference0`～`action.reference3` 的意義如下。

| 鍵 | `sinwave` | `vibrate` |
|---|---|---|
| `action.reference0` | 方向。0 為水平，其他值為垂直 | 水平搖動幅度 |
| `action.reference1` | 搖動幅度 | 垂直搖動幅度 |
| `action.reference2` | 往返一次的時間（毫秒）。0 表示不搖動 | 搖動間隔（毫秒） |
| `action.reference3` | 搖動時間（毫秒）。0 表示不停止 | 搖動時間（毫秒）。0 表示不停止 |

`life,orusuban` 是只在切換 ghost 期間顯示的 balloon。切換開始時顯示，結束時消失。呼叫 SAORI 後 30 秒內若未開始切換，就不會顯示。`position` 不能使用 `sakura` `kero` `sakurab` `kerob`。

```
[news]
position,sakura
skin,news.png
disparea.left,10
disparea.top,8
disparea.right,150
disparea.bottom,60
offset.y,40
font.color,#404040
life,5000 // 5秒で消える
```

### 事件

呼叫 SAORI 的 ghost 會收到下列事件。`life,orusuban` 的 balloon 不會觸發這些事件。

- `OnEBMouseClick`: balloon 被點擊。<br />Reference0: balloon 的名稱<br />Reference1: x座標<br />Reference2: y座標<br />Reference3: 識別ID<br />Reference4: 左鍵點擊為0，右鍵點擊為1
- `OnEBMouseDoubleClick`: balloon 被連按兩下。在第2次點擊時，取代 `OnEBMouseClick` 觸發。<br />Reference0～3: 與 `OnEBMouseClick` 相同
- `OnEBMouseMove`: 滑鼠在 balloon 上移動。最多約每0.5秒觸發1次。<br />Reference0～3: 與 `OnEBMouseClick` 相同

座標以圖片左上角為原點，以原始大小的像素數表示。

### 與原作的差異

- 原作依視窗標題尋找 SSP 的視窗，因此在視窗模式或非日文環境下，不會顯示角色旁的 balloon。內建功能則會顯示。
- 大小與位置的偏移會隨 shell 和 balloon 的縮放比例改變。
- 不會一直置頂，而是顯示在 ghost 視窗的正前方。
- 半透明圖片會保持半透明顯示。不透明圖片則與原作相同，左上角的顏色會變成透明。
- 原作在 SSP 中無法顯示的 `sakurab` `kerob` 也會顯示。
- `bln.txt` 會在每次顯示 balloon 時重新讀取。原作只在 load 時讀取1次。

## dsaudio \[SSP 2.9.40\]

相容於 miyama 的 `dsaudio.dll`（1.5.1）。使用與 ghost 的 `\![sound]` 相同的播放機制來播放聲音。引數與原作相同，使用位置引數，在 `Argument0` 傳入指令名稱，在 `Argument1` 傳入值。

- `hwnd`: 僅接受此參數。事件會傳送給該 ghost。
- `load`: 讀取 `Argument1` 指定的檔案。檔案存在時 `Result` 為 `S_OK`，不存在時為 `E_FAIL`（不會確認是否能播放）。`Value0` 回傳曲名、`Value1` 回傳演出者名稱、`Value2` 回傳專輯名稱（從 ID3、ASF、Vorbis comment 等標籤讀取。沒有標籤的項目為空）。在 Direct SSTP 中，相對路徑以 ghost 的 `master` 資料夾為基準（原作以 DLL 所在位置為基準）。正在播放的曲目不會停止。
- `play`: 播放以 `load` 載入的曲目。對播放中的曲目執行 `play` 不會有任何作用。對暫停中的曲目執行 `play`，會從暫停的位置繼續播放。若尚未執行 `load`，則回傳204。
- `pause`: 將已載入的曲目淡出後暫停。
- `stop`: 將已載入的曲目淡出後停止，並返回開頭。停止時不會觸發 `OnDSAPlayFinish`。
- `loop`: 在 `Argument1` 指定 `enable` / `disable`（預設為 `disable`）。啟用後，曲目結束時會返回開頭繼續播放。
- `volume`: 在 `Argument1` 指定0～10000（預設為10000）。省略 `Argument1` 時，會以 `Result` 回傳目前的值。音量依與原作相同的曲線決定（5000時約為-29dB）。
- `mvolume`: 原作會操作 Windows 的主音量，但 SSP 不會變更 OS 設定，因此只會記住並回傳該值（音量不會改變）。
- `seek`: 在 `Argument1` 指定0（開頭）～10000（結尾），以移動目前曲目的播放位置。
- `xfade`: 在 `Argument1` 以 `slow` / `normal` / `fast` 指定切換曲目時的交叉淡化速度。未指定時的速度設定比 `fast` 稍快（原作的 readme 寫著「預設為 `normal`」，但原作的實際預設值也如下表的「預設」列所示）。
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: 與歌詞相關的指令。尚未實作，會回傳204。

### 交叉淡化（`xfade`）

交叉淡化**不是用於循環播放**。執行 `play` 時，若有其他曲目正在播放，會在淡出原曲目的同時淡入新曲目。

| 情況 | 新曲目 | 原本播放的曲目 |
|---|---|---|
| `play`（其他曲目正在播放） | 以 `xfade` 的速度淡入 | 以 `xfade` 的速度淡出，消音後停止（返回開頭） |
| `play`（沒有正在播放的曲目。從暫停狀態繼續播放時也相同） | 約0.1秒內淡入 | - |
| `pause` / `stop` | - | 約0.7秒內淡出，消音後暫停 / 停止 |
| 循環返回開頭時 | 約0.1秒內淡入（不進行交叉淡化） | - |

新曲目從一半音量開始淡入。`xfade` 改變的時間如下。

| 設定 | 原曲目淡出至消音的時間 | 新曲目淡入至完整音量的時間 |
|---|---|---|
| `slow` | 約13秒 | 約7秒 |
| `normal` | 約5秒 | 約2.5秒 |
| `fast` | 約3秒 | 約1.4秒 |
| 預設 | 約2秒 | 約1秒 |

- 時間是音量最大時的參考值。從較低音量開始淡出時，時間會相應縮短。
- `xfade` 的設定從下一次 `play` 開始生效。
- `load` 不會停止正在播放的曲目。曲目切換在執行 `play` 時發生。

### 事件

呼叫 SAORI 的 ghost 會收到下列事件。

- `OnDSAPlayFinish`: 曲目播放至結尾（`loop` 停用時）。以 `stop` 停止時不會觸發。<br />Reference0: 以 `load` 指定的檔案名稱（保留指定時的形式，相對路徑仍為相對路徑）
- `OnDSAPlayLoop`: 循環播放時返回曲目開頭。<br />Reference0: 以 `load` 指定的檔案名稱

### 與原作的差異

- 相對路徑的基準不是DLL所在的位置；使用Direct SSTP時，基準是ghost的`master`資料夾。
- 對於未知的指令，原作會回傳200，但SSP會回傳400。
- 未實作與歌詞相關的指令。`mvolume`只會記住數值。
- 由於曲目以檔案路徑識別，即使對與正在播放的曲目相同的檔案執行`load`後再執行`play`，若曲目仍在播放中，也不會有任何動作。
