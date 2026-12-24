# `\![wait,syncobject,同期オブジェクト名,オプション]`

**カテゴリ:** Wait command

Waits until the named synchronization object (Mutex, Semaphore, Event, or WaitableTimer on Windows; WaitableTimer is supported from 2.8.28) becomes signaled.<br />
A Mutex is released after the wait, a Semaphore is released once after the wait, and no further action is taken on an Event or WaitableTimer after it is acquired.

The following options can be specified.

- **number or --timeout=number**: Timeout. If omitted or 0, waits indefinitely (until a script break); a value of 1 or greater specifies the wait time in milliseconds. In 2.8.28～2.9.52, the wait may be indefinite even if a timeout is specified.
- **--reset=0 or 1**: Whether to release a mutex or semaphore immediately after the wait. 1 releases it (default); 0 does not.

**対応:** SSP
