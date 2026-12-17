# system.cpu.(key)

**カテゴリ:** Property system

CPU information for the running environment. The strings that can be used for (key) are as follows.

- **load**: Load percentage (integer, smoothed using a moving average over an appropriate period of approximately one minute).
- **usage**: Load percentage (integer). Unlike `load`, this is the latest measurement without smoothing.
- **num**: Number of physical cores. The same value as `cores`.
- **cores**: Number of physical cores.
- **logicalprocessors**: Number of logical processors (threads). If SMT (Hyper-Threading) is enabled, this is twice the value of `cores`.
- **vendor**: Vendor name. Example: GenuineIntel
- **name**: Name. Example: 11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
- **clock**: Base clock frequency (MHz).
- **clockboost**: Maximum clock frequency when boosted (MHz). If unavailable, the same value as `clock`.
- **cache**: Cache sizes (KB), in L1 data, L1 instruction, L2, and L3 order, separated by ASCII spaces. A level that cannot be retrieved is 0. Example: 192 128 5120 8192<br />
  Depending on the CPU type and retrieval method, L1 and L2 may be the total for all cores or the size per core.
- **family**: CPU family. This is the x86/x64 CPUID value and may be unavailable on other CPUs.
- **model**: CPU model. Otherwise the same as `family`.
- **stepping**: CPU stepping. Otherwise the same as `family`.
- **vmbrand**: Hypervisor vendor name when running on a virtual machine. Examples: Microsoft Hv, KVMKVMKVM, VMwareVMware. Retrieval fails when not running on a virtual machine.
- **features**: List of recognizable instruction set extensions (separated by ASCII spaces). Example: MMX SSE SSE2 SSE3
- **(instruction set extension name)**: Specify a name listed in `features` (such as SSE2 or AVX2, case-insensitive) to get 1 if the extension is available or 0 if it is not. Retrieval fails for names unknown to SSP.

**対応:** SSP 2.6.26
