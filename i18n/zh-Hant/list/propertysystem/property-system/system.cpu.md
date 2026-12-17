# system.cpu.(鍵)

**カテゴリ:** 屬性系統

執行環境的 CPU 資訊。(鍵) 可填入的字串如下。

- **load**: 負載率（單位為％，整數，以約數分鐘為單位適當計算移動平均後平滑化）
- **usage**: 負載率（單位為％，整數）。與 `load` 不同，這是未經平滑化的最近測量值。
- **num**: 實體核心數。與 `cores` 的值相同。
- **cores**: 實體核心數。
- **logicalprocessors**: 邏輯處理器數（執行緒數）。啟用 SMT（超執行緒）時，為 `cores` 的兩倍。
- **vendor**: 廠商名稱。例如：GenuineIntel
- **name**: 名稱。例如：11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
- **clock**: 基本時脈頻率（MHz）。
- **clockboost**: 最大時脈頻率（加速時，單位為 MHz）。無法取得時與 `clock` 的值相同。
- **cache**: 快取容量（KB）。依 L1 資料、L1 指令、L2、L3 的順序以半形空格分隔。無法取得的層級為 0。例如：192 128 5120 8192<br />
  視 CPU 類型及取得方式而定，L1、L2 可能是所有核心的總容量，也可能是每個核心的容量。
- **family**: CPU 的家族。為 x86/x64 的 CPUID 值，其他 CPU 可能無法取得。
- **model**: CPU 的型號。同 `family`。
- **stepping**: CPU 的步進版本。同 `family`。
- **vmbrand**: 在虛擬機器上執行時，Hypervisor 的廠商名稱。例如：Microsoft Hv、KVMKVMKVM、VMwareVMware。若非虛擬機器則取得失敗。
- **features**: 可辨識的擴充指令清單（以半形空格分隔）。例如：MMX SSE SSE2 SSE3
- **(擴充指令名稱)**: 指定 `features` 中列出的名稱（如 SSE2、AVX2，不區分大小寫）時，若可使用該指令則為 1，否則為 0。SSP 不認識的名稱會取得失敗。

**対応:** SSP 2.6.26
