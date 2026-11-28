# Describe

**カテゴリ:** internal_system

返回内置模块函数的调用方式（位置参数数量、接受的选项、按名称选择的候选值）。<br />
向内置模块的函数传递未知选项或未知算法名称时，会以400（`invalid parameter`或`unsupported algorithm`）失败。在旧版SSP中使用新版SSP增加的选项或算法时就会发生这种情况。通过此函数预先查询，即可不调用函数而判断其是否可用。[ListFunctions](internal_system.ListFunctions.md)只能查询函数是否存在。

- **Argument1**: 模块名称（不区分大小写）
- **Argument2**: 函数名称（不区分大小写）

未注册的名称返回400（`unknown module`），模块中不存在的函数名返回400（`unknown function`）。缺少其中任一项时返回400（`invalid parameter`）。<br />
\[SSP 2.9.40\] [兼容模块](../compat.md)没有按函数区分的位置参数或选项（只有与原作相同的`Argument0`和`Argument1`及后续参数，也不接受`--async`），因此无法提供结果，返回400（`unsupported module`）。不检查函数名。兼容模块的命令名可通过[ListFunctions](internal_system.ListFunctions.md)查询。在SSP 2.9.39及以前版本中，兼容模块也返回400（`unknown module`）。

结果如下。

- **Result**: 函数名称（规范拼写）。
- **Value0**: 位置参数的最大数量。即`Argument1`及后续参数中可放在选项之前的数量。对于位置参数数量可变的函数（如`internal_file`的`MediaInfo`），这是其上限。
- **Value1**: 必需的位置参数数量。
- **Value2**: 位置参数数量可变时为`1`，数量固定时为`0`。参数数量可变的函数从第二个位置参数开始，将第一个以`--`开头的值及其后续内容解析为选项（[通用约定](../internal.md#関数と引数)）。
- **Value3**: 接受的选项名称，以逗号分隔。不带`--`。包含所有函数都接受的`async`。`--データ名-in=`形式的选项（如`data-in`、`key-in`）也按原样列出。
- **Value4以降**: 如果有从固定候选值中选择的参数或选项，每一项占一个值。格式为`名前=候補|候補|…`，名称对于位置参数为`Argument1`等（编号与请求中的`ArgumentN`相同），对于选项为`--digest`等。候选值的拼写与各函数说明中列出的名称相同。没有固定可选名称的函数不包含Value4及后续值。

`--out=`和`--data-in=`等格式的名称（[通用约定](../internal.md#バイト列の入力の形式)）以及[Format](../internal_time/internal_time.Format.md)的格式名称不包含在候选值中。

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

根据此结果，可将`Value4`按`=`和`|`分割，判断是否包含`x25519`，从而确定`x25519`是否可用。

**対応:** SSP 2.9.27
