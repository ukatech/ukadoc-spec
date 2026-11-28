# Describe

**カテゴリ:** internal_system

Returns how to call a built-in module's function: the number of positional arguments, accepted options, and available named choices.<br />
Built-in module functions fail with 400 (`invalid parameter` or `unsupported algorithm`) when passed an unknown option or algorithm name. This happens when options or algorithms added in a newer SSP are used in an older SSP. Checking with this function first lets you determine availability without calling the function. [ListFunctions](internal_system.ListFunctions.md) only reports whether a function exists.

- **Argument1**: Module name (case-insensitive)
- **Argument2**: Function name (case-insensitive)

An unregistered module name returns 400 (`unknown module`), and a function name not present in the module returns 400 (`unknown function`). If either is missing, returns 400 (`invalid parameter`).<br />
\[SSP 2.9.40\] [Compatibility modules](../compat.md) do not have per-function positional arguments or options (they only use `Argument0` and `Argument1` onward as in the originals, and do not accept `--async`), so they cannot be described. They return 400 (`unsupported module`). The function name is ignored. Instruction names for compatibility modules can be checked with [ListFunctions](internal_system.ListFunctions.md). In SSP 2.9.39 and earlier, compatibility modules also returned 400 (`unknown module`).

The results are as follows.

- **Result**: Function name (canonical spelling).
- **Value0**: Maximum number of positional arguments. This is the number of arguments from `Argument1` onward that can be placed before options. For functions with a variable number of positional arguments (such as `MediaInfo` in `internal_file`), this is the upper limit.
- **Value1**: Number of required positional arguments.
- **Value2**: `1` if the number of positional arguments is variable, or `0` if it is fixed. Functions with a variable number of arguments read the first value beginning with `--` in the second or a later position, and all subsequent values, as options ([common conventions](../internal.md#関数と引数)).
- **Value3**: A comma-separated list of accepted option names, without `--`. Includes `async`, which all functions accept. Options of the form `--データ名-in=` (such as `data-in` and `key-in`) are also listed as is.
- **Value4 onward**: If there are arguments or options selected from fixed sets of choices, one value is returned for each. The form is `名前=候補|候補|…`, where the name is `Argument1` or similar for a positional argument (using the same number as `ArgumentN` in the request), or `--digest` or similar for an option. Choices use the same spelling as the names in each function's documentation. No Value4 or later values are returned for functions without fixed choices.

Format names such as `--out=` and `--data-in=` ([common conventions](../internal.md#バイト列の入力の形式)) and format names for [Format](../internal_time/internal_time.Format.md) are not included among the choices.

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

From this result, you can determine whether `x25519` is available by splitting `Value4` on `=` and `|` and checking for `x25519`.

**対応:** SSP 2.9.27
