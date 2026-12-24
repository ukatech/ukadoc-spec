# `\![execute,dumpballoon,ディレクトリ,スコープID,prefix,イベントID]`

**カテゴリ:** 未分类命令

将指定 scope 的 balloon 当前绘制内容作为图像输出到指定目录。<br />
与 surface 不同，不能指定状态并重新绘制，而是直接输出当时 balloon 上绘制的内容。输出图像为应用缩放和半透明效果（包括淡入淡出）之前的原始尺寸图像。<br />
即使 balloon 隐藏，只要绘制内容仍然存在，就会输出。<br />
输出文件名为 prefix+scope ID+.png（例如：balloon0.png）。<br />
scope ID：指定与 `\s` 标签所用的相同 ID。<br />
prefix：（可省略）添加到输出文件名前的字符串。省略时为 balloon。<br />
事件 ID：（可省略）输出完成后触发指定事件。Reference0 包含成功输出的文件数（0 或 1）。<br />
输出目标的限制与 `\![execute,dumpsurface]` 相同。超出限制范围时不输出任何内容，并记录到错误日志。

\[2.9.08\] 也可以使用以下格式指定。以 -- 开头的参数顺序不限，也可与上述各参数混用（不以 -- 开头的参数按出现顺序视为目录、scope ID、prefix、事件 ID）。<br />
除目录外均可省略，省略 scope ID 时为 0。

- **--dir=目录**: 输出目标目录。
- **--scope=scope ID**: scope ID。省略时为 0。
- **--prefix=prefix**: 添加到输出文件名前的字符串。省略时为 balloon。
- **--event=事件ID**: 事件 ID。--async= 的作用相同。省略时不触发事件。
- **--hide=项目**: 输出不绘制指定项目而重新绘制的内容。省略时，直接输出显示的内容。不影响正在显示的 balloon。指定多个项目时，须像 "--hide=balloonmarker,balloonnum" 这样用逗号分隔，并用双引号括住整个参数。<br />
  balloonmarker：SSTP 标记（`\![set,balloonmarker]` 的显示内容及通过 SSTP 接收的脚本的发送源显示）<br />
  balloonnum：`\![set,balloonnum]` 的显示内容<br />
  指定此项时，输出的不是当时的绘制内容，而是根据当时状态重新绘制的内容（即使处于 `\![lock,balloonrepaint]` 期间也会重新绘制）。

**対応:** SSP 2.9.02

## 記述例

```sakurascript
SSTPマーカーとballoonnumを除いて、\0のバルーンをdumpフォルダに出力する。\![execute,dumpballoon,--dir=dump,--scope=0,"--hide=balloonmarker,balloonnum"]
```
