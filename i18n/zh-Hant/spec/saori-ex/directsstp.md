# SAORI over DirectSSTP

## 傳送方式

與 [Direct SSTP](../sstp/direct.md) 相同，使用 `WM_COPYDATA`（`dwData = 9801`），在 `lpData` 中放入 SAORI/1.0 要求而非 SSTP 要求，並傳送至自己 ghost 的視窗（[FMO](../fmo-mutex/index.md) 的 `hwnd`）。<br />
視窗與 `WM_COPYDATA` 的處理方式（使用 SendMessage 系列函式傳送、`cbData` 等）與 Direct SSTP 相同。

```
EXECUTE SAORI/1.0
Module: internal_crypto
Charset: UTF-8
Sender: YAYA
SecurityLevel: Local
HWnd: 1234
Argument0: Digest
Argument1: sha256
Argument2: abc
```

- **Module**: 【必要】要呼叫的模組名稱。以 DLL 名稱去掉 `.dll` 的形式書寫（例如：`internal_crypto`、`string`）。不區分大小寫。<br />
  若未指定則回傳 400（`ErrorDescription: invalid parameter`），若模組不存在則回傳 400（`ErrorDescription: unknown module`）。
- **HWnd**: 接收回覆的視窗。省略時使用 `WM_COPYDATA` 的 `wParam` 所指定的視窗（與 Direct SSTP 的 SSTP 規則相同）。
- **Charset**: 要求的字元編碼。回應也會使用相同的字元編碼。
- **SecurityLevel**: 在 Direct SSTP 中一律視為 `Local`（不檢查標頭的值）。
- **Sender**: 呼叫端的名稱。baseware 不會使用此值。
- **Argument\[n\]**: 引數。與 SAORI/1.0 相同。

## 接收回應

回應會透過 `WM_COPYDATA`（`dwData = 9801`）傳送至 `HWnd`（或 `wParam`）所指定的視窗。內容是以 `SAORI/` 開頭的 SAORI/1.0 回應。<br />
由於 baseware 會在處理要求的過程中傳送回覆，因此回覆會在傳送端的 SendMessage 返回之前送達。

## 接受的傳輸途徑

SAORI over DirectSSTP 僅透過 Direct SSTP 接受要求。<br />
若透過 socket SSTP 或 SSTP over HTTP 傳送 SAORI/1.0 要求，會回傳 `SAORI/1.0 400 Bad Request` 和 `ErrorDescription: direct sstp only`（SSTP over HTTP 會將此回應放在 HTTP 200 的本文中回傳）。<br />
SAORI 要求不會記錄在 SSTP 日誌中。

## 呼叫端的 ghost

傳送至 ghost 的視窗時，該 ghost 就是呼叫端。<br />
例如傳送至 baseware 的主視窗等，無法判定呼叫端 ghost 的情況下，會視為「沒有 ghost」（不會像 Direct SSTP 的 SSTP 一樣，以顯示中的 ghost 代替）。不使用 ghost 的處理會正常運作，依賴 ghost 的處理（以事件傳遞結果的[非同步呼叫](async.md)、以 ghost 資料夾為基準的相對路徑等）則會回傳 400（`ErrorDescription: ghost required`）。<br />
不檢查 `ReceiverGhostName` / `ReceiverGhostHWnd` / `ReceiverGhostUUID` 標頭。

## 避免混淆回覆

baseware 會將以 `SAORI/`（以及 `SSTP/`）開頭的接收內容視為回覆，不會將其當作要求處理。

## 判定功能

要確認模組是否可用，請在 `GET Version SAORI/1.0` 中加入 `Module` 後傳送。若可使用，會回傳 `SAORI/1.0 200 OK`（在 SSP 中為 `Result: SSP Internal`）。<br />
不支援此擴充功能的 SSP（2.9.12 以前）會將 SAORI/1.0 要求解讀為 SSTP 要求，並回傳 SSTP 錯誤（對 `GET Version` 回傳 `SSTP/1.0 501 Not Implemented`，對 `EXECUTE` 回傳 `SSTP/1.0 400 Bad Request`）。<br />
傳送端應判定「若回覆不是以 `SAORI/1.0 200` 開頭則無法使用」、「若沒有收到回覆則無法使用」。<br />
SSP 內建模組及其函式的清單可透過 [internal_system](internal_system/index.md) 取得（\[SSP 2.9.40\] 也可取得[相容模組](compat.md)的名稱）。函式接受的選項及演算法名稱（包含較新 SSP 版本中新增的項目）可透過 [Describe](internal_system/internal_system.Describe.md) 查詢。

## ErrorDescription

失敗時，回應會在 `ErrorDescription` 標頭中附上失敗原因（固定的英文文字）。此標頭不存在於 SAORI/1.0 原始規格中，是仿照 SHIORI/3.0 的同名標頭設計的。<br />
各模組共用的項目如下。其他項目請參閱各模組的說明。

- **direct sstp only**: 400。透過 Direct SSTP 以外的途徑傳送時。
- **unknown module**: 400。`Module` 指定的模組不存在時。
- **unknown function**: 400。模組中不存在指定的函式名稱（`Argument0`）時。
- **ghost required**: 400。無法判定呼叫端 ghost，卻要求執行依賴 ghost 的處理時。
- **invalid parameter**: 400。缺少 `Module`、缺少引數或引數錯誤時。

相容模組（相容於 DLL 形式的 SAORI）可能會依照原作回傳不含 `ErrorDescription` 的 400。

## 標頭值中不可使用的內容

SAORI 的標頭值中不能包含換行，開頭和結尾也不能有空白（可以包含逗號）。對於此類資料，使用內建模組時請透過 `--data-in=base64` 等[格式](internal.md#バイト列の入力の形式)傳遞。
