# system.memory.(key)

**カテゴリ:** Property system

Physical memory information for the running environment. The strings that can be used for (key) are as follows.

- **load**: Usage percentage (integer, smoothed using a moving average over an appropriate period of approximately one minute).
- **os**: Usage percentage (integer). Unlike `load`, this is the latest value reported by the OS without smoothing.
- **phyt**: Total physical memory (MB).
- **phya**: Available physical memory (MB).

**対応:** SSP 2.6.26
