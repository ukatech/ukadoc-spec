# InputBox 选项

以 `--名前=値` 的形式指定。所有选项均可省略。

- **--option=(noclose|noclear)**: noclose：输入后不关闭 inputbox，继续显示。<br />
  noclear：输入后不清空输入内容，继续显示。<br />
  与 noclose 同时指定（例如：`\![open,inputbox,入力内容,--option=noclose,--option=noclear]`）。<br />
  省略时，输入后关闭 inputbox。<br />
  noclear 对不输入文字的 inputbox（sliderinput、dateinput、timeinput、ipinput）无效。
- **--text=默认显示内容**: 初始显示的字符串。<br />
  sliderinput 为当前值,最小值,最大值；dateinput 为年,月,日；timeinput 为时,分,秒；ipinput 为4个数字。由于包含逗号，需像 `"--text=50,0,100"` 这样用 " 将整体括起来。<br />
  省略时为空。sliderinput 为0,0,100，dateinput 和 timeinput 为当前日期和时间，ipinput 为0.0.0.0。
- **--placeholder=提示文本 \[2.9.10\]**: 仅在输入栏为空时以浅色显示的字符串，用于提示应输入什么内容（相当于 HTML 的 placeholder）。输入文字后消失，清空后重新显示。<br />
  与 --text= 不同，该文本不包含在输入内容中，也不计入 --limit= 的字符数。<br />
  文字颜色可通过 balloon 的 [communicatebox.placeholder.color](../../../descript/balloon/descript-txt/communicatebox.placeholder.color.r.md) 指定。未指定时，使用将输入栏文字颜色向背景色靠拢并进一步降低饱和度后的颜色。<br />
  对 inputbox、passwordinput、textareabox 有效（在 passwordinput 中也不遮蔽，直接显示）。在 textareabox 中用 `\1` 表示换行。
- **--timeout=超时毫秒数**: 输入框自动关闭前的时间。省略或指定为零以下时，不自动关闭。
- **--balloon=ID**: 指定填入 balloonc?.png/txt 中 ? 位置的 ID，使用该 ID 对应的图像。<br />
  省略时由输入框类型决定：communicatebox 为1，teachbox 为2，textareabox 为5，其他为3。balloon 中没有该图像时使用0（textareabox 除外。参见 [`\![open,textareabox]`](bang-open-textareabox-ID.md)）。 (SSP 2.6.23)
- **--limit=文字输入长度限制**: 限制输入框中可输入的字符数。省略或指定为零以下时，不限制。
- **--reference=附加信息**: 将指定的附加信息添加到 OnUserInput 的 Reference3，或以 On 开头的指定事件的 Reference2 及后续项中。重复指定时，依次填入后续 Reference。省略时不添加。
