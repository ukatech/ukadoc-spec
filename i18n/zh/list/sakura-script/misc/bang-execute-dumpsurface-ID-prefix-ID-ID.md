# `\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト,prefix,イベントID,ゼロ位置切り出し,アニメーションID]`

**カテゴリ:** 未分类命令

将合成后的 surface 图像输出到指定目录。<br />
如果不指定事件ID，脚本将暂停执行，直到处理完成。<br />
scope ID：指定与 `\s` 标签使用的ID相同的ID。此设置会影响 dressup 状态等依赖 scope 的处理。<br />
surface 列表：指定与 [surface ID指定](../../../descript/shell-surfaces/surface-brace/caption_surfacebraceid.md)相同的格式，或指定以下值。<br />
\_\_system_surface_all\_\_：输出所有作为 shell 有效的 surface<br />
\_\_system_surface_defined\_\_：仅输出 surfaces.txt 中定义的所有 surface<br />
参考：如果要在 Sakura Script 的方括号参数中指定逗号，可以用 " " 将其括起来。<br />
prefix：（可省略）添加到输出文件名前面的字符串。省略时为 surface。<br />
事件ID：（可省略）指定后，输出将与后续 Sakura Script 的执行同时进行，完成后触发指定事件。Reference0 中包含输出成功的文件数。<br />
从零位置截取：（可省略）省略时为0。指定为1时，无论动画如何定义，都从0,0开始转储，忽略负坐标部分。<br />
动画ID：（可省略）指定后，在输出各 surface 的普通图像（prefix+surface编号.png）之后，以与 `\i[ID]` 相同的方式播放该动画，每次图案变化时输出一张图像，文件名从 prefix+surface编号\_0000.png 开始，使用从0开始的4位序号。只能指定一个ID。详情与启动选项 --dump-animation 相同。事件的 Reference0 中包含包括序列图像在内的文件数。\[2.9.05\]<br />
出于安全考虑，输出目标仅限于 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其下级目录。<br />
此外，由于此限制可能会适时加强，最好将输出目标限定在存放 ghost 自身数据的文件夹及其下级目录中。<br />
如果输出目标超出限制范围，则不输出任何内容，并记录到错误日志中。

\[2.9.08\] 也可以使用以下格式指定。以 -- 开头的参数顺序不限，也可以与上述各参数混用（不以 -- 开头的参数按出现顺序依次视为目录、scope ID、surface 列表、prefix、事件ID、从零位置截取、动画ID）。<br />
除目录和 surface 列表外均可省略，省略 scope ID 时为0。如果省略 surface 列表，则不输出任何内容。

- **--dir=目录**：输出目标目录。
- **--scope=scope ID**：scope ID。省略时为0。
- **--surface=surface 列表**：surface 列表。不可省略。包含逗号时，应如 "--surface=0,10" 这样用双引号括起整个参数。
- **--prefix=prefix**：添加到输出文件名前面的字符串。省略时为 surface。
- **--event=事件ID**：事件ID。--async= 也有相同作用。省略时，脚本将暂停执行，直到处理完成。
- **--fromzero=布尔值**：从零位置截取。省略时为0。
- **--animation=动画ID**：动画ID。省略时不指定。

**対応:** SSP \[2.5.98\]

## 記述例

```sakurascript
\0のサーフェス0～9をdumpフォルダに出力する。\![execute,dumpsurface,--dir=dump,--scope=0,"--surface=0-9"]
```
