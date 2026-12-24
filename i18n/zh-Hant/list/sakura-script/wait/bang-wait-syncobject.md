# `\![wait,syncobject,同期オブジェクト名,オプション]`

**カテゴリ:** 等待指令

等待指定名稱的同步物件（在 Windows 上為 Mutex、Semaphore、Event、WaitableTimer（自2.8.28起））進入有訊號狀態。<br />
Mutex 在等待後釋放，Semaphore 在等待後釋放1個計數，Event 和 WaitableTimer 在取得後不進行任何操作。

可指定以下選項。

- **數值 或 --timeout=數值**: 逾時時間。省略或設為0時無限等待（直到腳本中斷），指定1以上時等待指定毫秒數。在2.8.28～2.9.52中，即使指定了時間也可能無限等待。
- **--reset=0 or 1**: 是否在等待結束後立即釋放 mutex 和 semaphore。1為釋放（預設），0為不釋放。

**対応:** SSP
