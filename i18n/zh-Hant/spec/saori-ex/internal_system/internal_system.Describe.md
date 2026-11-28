# Describe

**カテゴリ:** internal_system

回傳內建模組函式的呼叫方式（位置引數的數量、接受的選項、依名稱選擇的候選值）。<br />
若向內建模組的函式傳入不認識的選項或演算法名稱，函式會以 400（`invalid parameter` 或 `unsupported algorithm`）失敗。在舊版 SSP 中使用新版 SSP 新增的選項或演算法時，就會發生這種情況。事先透過此函式查詢，就能在不呼叫函式的情況下判斷是否可用。[ListFunctions](internal_system.ListFunctions.md)只能查詢函式是否存在。

- **Argument1**: 模組名稱（不區分大小寫）
- **Argument2**: 函式名稱（不區分大小寫）

未註冊的名稱會回傳 400（`unknown module`），該模組中不存在的函式名稱會回傳 400（`unknown function`）。缺少任一引數則回傳 400（`invalid parameter`）。<br />
\[SSP 2.9.40\] [相容模組](../compat.md)沒有各函式專屬的位置引數或選項（只有與原作相同的 `Argument0` 和 `Argument1` 之後的引數，也不接受 `--async`），因此無法提供資訊，會回傳 400（`unsupported module`），且不檢查函式名稱。相容模組的命令名稱可透過 [ListFunctions](internal_system.ListFunctions.md)查詢。SSP 2.9.39 以前，相容模組也會回傳 400（`unknown module`）。

結果如下。

- **Result**: 函式名稱（標準拼寫）。
- **Value0**: 位置引數的最大數量。即 `Argument1` 之後可放在選項之前的引數數量。對於位置引數數量可變的函式（如 `internal_file` 的 `MediaInfo`），此值為其上限。
- **Value1**: 必要位置引數的數量。
- **Value2**: 位置引數數量可變時為 `1`，數量固定時為 `0`。位置引數數量可變的函式會將第二個位置之後第一個以 `--` 開頭的值及其後續內容視為選項（[共通規約](../internal.md#関数と引数)）。
- **Value3**: 以逗號分隔列出的可接受選項名稱。不含 `--`。包含所有函式都接受的 `async`。`--データ名-in=` 形式的選項（如 `data-in`、`key-in`）也會原樣列出。
- **Value4 之後**: 若有從固定候選值中選擇的引數或選項，每一項會佔用一個值。格式為 `名前=候補|候補|…`，名稱為位置引數時是 `Argument1` 等（與請求中的 `ArgumentN` 編號相同），選項則是 `--digest` 等。候選值的拼寫與各函式說明中所列的名稱相同。沒有固定可選名稱的函式不會包含 Value4 之後的值。

`--out=`、`--data-in=` 等格式的名稱（[共通規約](../internal.md#バイト列の入力の形式)）以及 [Format](../internal_time/internal_time.Format.md) 的格式名稱不包含在候選值中。

## 記述例

```
Argument0: Describe
Argument1: internal_crypto
Argument2: KeyAgreement

→ Result: KeyAgreement
→ Value0: 3
→ Value1: 3
→ Value2: 0
→ Value3: key-in,peer-in,out,async
→ Value4: Argument1=secp256k1|x25519|p256
```

根據此結果，可將 `Value4` 以 `=` 和 `|` 分割，再依是否包含 `x25519` 判斷能否使用 `x25519`。

**対応:** SSP 2.9.27
