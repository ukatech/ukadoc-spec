# OnNSLookupFailure

**カテゴリ:** 其他通信事件

`\![execute,nslookup]`执行失败时触发。

- **Reference0**: --event指定的原始字符串
- **Reference1**: --host指定的原始字符串
- **Reference2**: 正向解析时为lookup，反向解析时为reverse
- **Reference3** \[2.9.48\]: 仅在指定--type等参数直接查询DNS时提供。失败原因，为以下之一。
  - `nxdomain`: 该名称不存在
  - `nodata`: 名称存在，但没有该类型的记录
  - `servfail`: 服务器返回了失败响应
  - `refused`: 服务器拒绝了查询
  - `timeout`: 服务器无响应
  - `empty`: 查询成功但结果为空（例如在Windows 10上查询HTTPS时）
  - `invalid`: 名称无效，或对IP指定了PTR以外的类型
  - `unsupported`: 指定了无法查询的类型
  - `unreadable`: 无法将指定类型的记录内容转换为字符串
  - `badserver`: --server指定的服务器无法解析为IPv4地址
  - `failed`: 其他失败

**対応:** SSP
