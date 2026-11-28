# 相容模組

SSP 內建下列常用 SAORI DLL 的相容功能。當 ghost load 這些 DLL 時，SSP 不會讀取 DLL，而會替換成內建功能（依檔案名稱判定）。<br />
\[SSP 2.9.13\] 也可以透過 Direct SSTP，以 DLL 名稱去掉 `.dll` 後的名稱（例如 `Module: string`）呼叫這些模組。引數和回傳值與原版 SAORI 相同。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari`（`osuwari` 為 \[SSP 2.9.33\]）

\[SSP 2.9.40\] 可透過 Direct SSTP，使用 [internal_system](internal_system/index.md) 的 [ListModulesCompat](internal_system/internal_system.ListModulesCompat.md) 查詢相容模組名稱，使用 [ListFunctions](internal_system/internal_system.ListFunctions.md) 查詢命令名稱。

\[SSP 2.9.40\] `dsaudio` 與上述模組不同，不會將 DLL 的 load 替換成內建功能。只能透過 Direct SSTP 以 `Module: dsaudio` 呼叫時使用（如果 ghost 有 `dsaudio.dll`，則會讀取真正的 DLL）。

- Direct SSTP 沒有 `load` / `unload`，因此各 ghost 分別持有狀態的模組（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio`）會在該 ghost 首次呼叫時初始化，並在 ghost 結束時（包括重新載入 SHIORI）捨棄。與以 DLL 形式 load 的模組不共用狀態。
- 在沒有 ghost 的呼叫中，依賴 ghost 的處理（`httpc` 的取得、儲存及 `bg`、`hanayu` 的 `show`、`mciaudio` 的 `load` / `play` / `loop` / `stop`、`dsaudio` 的 `load` / `play`）會回傳 400（`ghost required`）。
- `houchi` 是在 load 時運作的模組，因此從 Direct SSTP 呼叫不會發生任何事。
- Direct SSTP 的要求由 SSP 的主執行緒處理，因此請在 `httpc` 的取得操作中加上 `bg`（若不加上，取得期間 SSP 的畫面會停住）。

## osuwari \[SSP 2.9.33\]

這是 ukiya 的 `Osuwari.dll` 相容模組。使 ghost 視窗追蹤前景視窗、指定視窗或螢幕的矩形區域（與 [`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md) 的處理相同，選項的意義也記載於該頁）。引數與原版相同，皆為位置引數。

- `START`: 從 `Argument1` 起依序指定受控制的 HWND / 追蹤對象（`ACTIVE` `FIX` `@タイトル` `#ハンドル`） / 原點（`TL` `TR` `BL` `BR`） / x 偏移 / y 偏移 / 更新間隔（毫秒；0 表示 100） / （可省略）選項（`XMOVE` `YMOVE` `NOCLIP` `BACK`，以空格分隔。`BACK` 會使視窗位於目標視窗正後方，原版沒有此選項） / （可省略）無法坐下時的設定（`DESKTOP` `WORKAREA` 與 `CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`，以空格分隔） / （可省略）超出畫面邊界的邊距（`左_上_右_下`）。
  - 若省略第 7 個及之後的引數，會沿用前一次 `START` 的值。此行為與原版相同。`\![set,alignmenttodesktop,osuwari,…]` 則每次都會將省略的選項設為預設值（不會沿用）。
  - 受控制的 HWND 只能指定透過 `OnHWND` 事件（`hwnd`）通知的**該 ghost 的角色視窗**。不會移動其他視窗（找不到時回傳 500）。
- `STOP`: 停止由 SAORI 設定的坐下狀態，並將對齊方式恢復為 ghost、shell 的預設值（`descript.txt`）。若 `descript.txt` 的預設值為 osuwari，則會重新以 osuwari 坐下。不會停止透過 `\![set,alignmenttodesktop,osuwari,…]` 設定的狀態。解除載入 SAORI 時（包括重新載入 SHIORI）也會停止。
- 成功時回傳 204，引數不足或無法解析時回傳 400，找不到受控制的 HWND 時回傳 500（`source window is not exist`）。
- 與原版的差異如下。
  - 視窗矩形以視覺上的邊框測量。
  - 基準畫面為目標視窗所在的螢幕（超出畫面邊界則以所有螢幕合併的區域判定）。
  - 沒有原版在指定 `DESKTOP` 時 `side` 總是變成 `TOP` 的問題。
  - 不會坐在最小化或隱藏的視窗上。
  - 不需要在 shell 的 `descript.txt` 中寫入 `seriko.alignmenttodesktop,free`。
- 更改名稱的 DLL（例如 `osuwari0.dll`）不在相容範圍內，會讀取真正的 DLL。

## dsaudio \[SSP 2.9.40\]

這是 miyama 的 `dsaudio.dll`（1.5.1）相容模組。使用與 ghost 的 `\![sound]` 相同的播放機制播放聲音。引數與原版相同，皆為位置引數，在 `Argument0` 傳入命令名稱，在 `Argument1` 傳入值。

- `hwnd`: 僅接受此引數。事件會傳送給該 ghost。
- `load`: 載入 `Argument1` 指定的檔案。檔案存在時 `Result` 為 `S_OK`，不存在時為 `E_FAIL`（不會確認是否能播放）。`Value0` 回傳曲名、`Value1` 回傳演出者名稱、`Value2` 回傳專輯名稱（從 ID3、ASF、Vorbis comment 等標籤讀取；沒有標籤的項目為空）。在 Direct SSTP 中，相對路徑以 ghost 的 `master` 資料夾為基準（原版以 DLL 所在位置為基準）。正在播放的曲目不會停止。
- `play`: 播放以 `load` 載入的曲目。對播放中的曲目執行 `play` 不會有任何動作。對暫停中的曲目執行 `play`，會從暫停的位置繼續播放。若尚未執行 `load`，則回傳 204。
- `pause`: 將載入的曲目淡出後暫停。
- `stop`: 將載入的曲目淡出後停止，並回到開頭。以此方式停止時不會觸發 `OnDSAPlayFinish`。
- `loop`: 在 `Argument1` 指定 `enable` / `disable`（預設為 `disable`）。啟用後，曲目結束時會回到開頭繼續播放。
- `volume`: 在 `Argument1` 指定 0～10000（預設為 10000）。若省略 `Argument1`，會在 `Result` 回傳目前的值。音量依與原版相同的曲線決定（5000 時約為 -29dB）。
- `mvolume`: 原版會操作 Windows 的主音量，但 SSP 不會變更 OS 設定，因此只會記住並回傳該值（音量不會改變）。
- `seek`: 在 `Argument1` 指定 0（開頭）～10000（結尾），移動目前曲目的播放位置。
- `xfade`: 在 `Argument1` 以 `slow` / `normal` / `fast` 指定切換曲目時的交叉淡化速度。未指定時的速度比 `fast` 稍快（原版 readme 雖然寫著「預設為 `normal`」，但原版實際的預設值也如下表「預設」列所示）。
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: 與歌詞相關的命令。尚未實作，會回傳 204。

### 交叉淡化（`xfade`）

交叉淡化**不是用於循環播放**。發出 `play` 時，若有其他曲目正在播放，會將原曲目淡出，同時將新曲目淡入。

| 情況 | 新曲目 | 原播放曲目 |
|---|---|---|
| `play`（其他曲目正在播放） | 以 `xfade` 的速度淡入 | 以 `xfade` 的速度淡出，消音後停止（回到開頭） |
| `play`（沒有正在播放的曲目；從暫停恢復播放時也相同） | 約 0.1 秒淡入 | - |
| `pause` / `stop` | - | 約 0.7 秒內淡出，消音後暫停 / 停止 |
| 循環回到開頭時 | 約 0.1 秒淡入（不進行交叉淡化） | - |

新曲目會從一半音量開始淡入。`xfade` 可變更的時間如下。

| 設定 | 原播放曲目淡出所需時間 | 新曲目完全淡入所需時間 |
|---|---|---|
| `slow` | 約 13 秒 | 約 7 秒 |
| `normal` | 約 5 秒 | 約 2.5 秒 |
| `fast` | 約 3 秒 | 約 1.4 秒 |
| 預設 | 約 2 秒 | 約 1 秒 |

- 時間為音量最大時的參考值。從較小音量開始淡出時，時間會相應縮短。
- `xfade` 的設定從下一次 `play` 起生效。
- `load` 不會停止正在播放的曲目。曲目切換會在 `play` 時發生。

### 事件

呼叫 SAORI 的 ghost 會收到下列事件。

- `OnDSAPlayFinish`: 曲目播放至結尾（`loop` 停用時）。以 `stop` 停止時不會觸發。<br />Reference0: 以 `load` 指定的檔案名稱（保留指定時的形式；相對路徑仍為相對路徑）
- `OnDSAPlayLoop`: 循環播放時回到曲目開頭。<br />Reference0: 以 `load` 指定的檔案名稱

### 與原版的差異

- 在 Direct SSTP 中，相對路徑以 ghost 的 `master` 資料夾為基準，而非 DLL 所在位置。
- 對於未知命令，原版回傳 200，SSP 則回傳 400。
- 未實作與歌詞相關的命令。`mvolume` 僅記住數值。
- 由於曲目以檔案路徑識別，因此即使對與正在播放的曲目相同的檔案執行 `load` 後再執行 `play`，只要該曲目仍在播放，就不會有任何動作。
