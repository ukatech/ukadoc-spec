# OnNSLookupComplete

**カテゴリ:** 其他通信事件

`\![execute,nslookup]`执行成功时触发。

- **Reference0**: --event指定的原始字符串
- **Reference1**: --host指定的原始字符串
- **Reference2**: 正向解析时为lookup，反向解析时为reverse
- **Reference3**: 执行结果。正向解析时为IP，反向解析时为主机名。指定--type等参数直接查询DNS时（\[2.9.48\]），为指定类型的第一条记录的内容（例如：MX为`10 mx.example.com`）。
- **Reference4及之后** \[2.9.48\]: 仅在指定--type等参数直接查询DNS时提供。每条找到的记录对应一个Reference，包含以字节值1（`\1`）分隔的名称、TTL（秒）、类型、内容和段。段为`answer`、`authority`、`additional`中的一个。除指定类型的记录外，也可能包含CNAME等相关记录。不包含内容无法转换为字符串的相关记录。

**対応:** SSP
