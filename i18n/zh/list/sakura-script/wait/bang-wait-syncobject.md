# `\![wait,syncobject,同期オブジェクト名,オプション]`

**カテゴリ:** 等待命令

等待指定的命名同步对象(在Windows上为Mutex,Semaphore,Event,WaitableTimer(从2.8.28起))进入有信号状态。<br />
Mutex在等待后释放，Semaphore在等待后释放1次，Event和WaitableTimer在获取后不做特别操作。

可以指定以下选项。

- **数值 或 --timeout=数值**: 超时时间。省略或为0时无限等待(直到脚本被中断)，指定1以上的值时等待指定的毫秒数。在2.8.28～2.9.52中，即使指定了超时时间也可能无限等待。
- **--reset=0 or 1**: 是否在等待结束后立即释放mutex和semaphore。1为释放（默认），0为不释放。

**対応:** SSP
