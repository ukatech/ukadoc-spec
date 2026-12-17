# system.cpu.(键)

**カテゴリ:** 属性系统

运行环境的CPU信息。(键)中填入的字符串如下。

- **load**: 负载率（单位为％，整数，通过适当计算分钟级移动平均值进行平滑）
- **usage**: 负载率（单位为％，整数）。与`load`不同，这是未经平滑处理的最近测量值。
- **num**: 物理核心数。与`cores`的值相同。
- **cores**: 物理核心数。
- **logicalprocessors**: 逻辑处理器数（线程数）。启用SMT（超线程）时为`cores`的两倍。
- **vendor**: 厂商名称。例如：GenuineIntel
- **name**: 名称。例如：11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
- **clock**: 基础时钟频率（MHz）。
- **clockboost**: 最大时钟频率（加速时，单位为MHz）。无法获取时与`clock`的值相同。
- **cache**: 缓存容量（KB）。按L1数据、L1指令、L2、L3的顺序以半角空格分隔。无法获取的层级为0。例如：192 128 5120 8192<br />
  根据CPU类型和获取方法，L1、L2可能是所有核心的总容量，也可能是每个核心的容量。
- **family**: CPU系列。为x86/x64的CPUID值，其他CPU可能无法获取。
- **model**: CPU型号。同`family`。
- **stepping**: CPU步进。同`family`。
- **vmbrand**: 在虚拟机上运行时的虚拟机监控程序厂商名称。例如：Microsoft Hv、KVMKVMKVM、VMwareVMware。如果不是虚拟机则获取失败。
- **features**: 可识别的扩展指令列表（以半角空格分隔）。例如：MMX SSE SSE2 SSE3
- **(扩展指令名)**: 指定`features`中列出的名称（如SSE2、AVX2，不区分大小写）时，若可使用该指令则为1，否则为0。SSP不认识的名称会获取失败。

**対応:** SSP 2.6.26
