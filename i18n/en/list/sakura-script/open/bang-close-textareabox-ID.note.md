# InputBox options

Specify options in the form `--名前=値`. All options are optional.

- **--option=(noclose|noclear)**: noclose: Keep the inputbox open after input is submitted.<br />
  noclear: Keep the entered content displayed without clearing it after input is submitted.<br />
  Specify it together with noclose (example: `\![open,inputbox,入力内容,--option=noclose,--option=noclear]`).<br />
  If omitted, the inputbox closes after input is submitted.<br />
  noclear has no effect on inputboxes that do not accept text input (sliderinput, dateinput, timeinput, ipinput).
- **--text=default display**: The string to display initially.<br />
  For sliderinput, the current value, minimum, and maximum; for dateinput, the year, month, and day; for timeinput, the hour, minute, and second; for ipinput, four numbers. Because these contain commas, enclose the entire value in double quotes, as in `"--text=50,0,100"`.<br />
  If omitted, the field is empty. For sliderinput, the default is 0,0,100; for dateinput and timeinput, the current date and time; for ipinput, 0.0.0.0.
- **--placeholder=hint text \[2.9.10\]**: A string displayed faintly only when the input field is empty to indicate what to enter (equivalent to an HTML placeholder). It disappears when text is entered and reappears when the field is empty again.<br />
  Unlike --text=, it is not included in the input and does not count toward the --limit= character limit.<br />
  The text color can be specified using the balloon's [communicatebox.placeholder.color](../../../descript/balloon/descript-txt/communicatebox.placeholder.color.r.md). If not specified, the input field's text color is shifted toward the background color and further desaturated.<br />
  Supported by inputbox, passwordinput, and textareabox (the text is displayed unmasked even in passwordinput). In textareabox, `\1` represents a line break.
- **--timeout=timeout in milliseconds**: The time before the input box closes automatically. If omitted or set to zero or less, it does not close automatically.
- **--balloon=ID**: Specify the ID that replaces ? in balloonc?.png/txt to use the image corresponding to that ID.<br />
  If omitted, the ID depends on the input box type: 1 for communicatebox, 2 for teachbox, 5 for textareabox, and 3 for others. If the balloon lacks that image, the ID is 0 (except for textareabox; see [`\![open,textareabox]`](bang-open-textareabox-ID.md)). (SSP 2.6.23)
- **--limit=character input limit**: Limits the number of characters that can be entered in the input box. If omitted or set to zero or less, there is no limit.
- **--reference=additional information**: Adds the specified additional information to Reference3 of OnUserInput, or to Reference2 onward of a specified event whose name starts with On. Repeated options fill successive References in order. If omitted, nothing is added.
