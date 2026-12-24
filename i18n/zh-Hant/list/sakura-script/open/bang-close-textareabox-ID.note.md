# InputBox 選項

以 `--名前=値` 的形式指定。全部都可以省略。

- **--option=(noclose|noclear)**: noclose：輸入後不關閉 inputbox，繼續顯示。<br />
  noclear：輸入後不清除輸入內容，繼續顯示。<br />
  與 noclose 同時指定（例：`\![open,inputbox,入力内容,--option=noclose,--option=noclear]`）。<br />
  省略時，輸入後會關閉 inputbox。<br />
  noclear 對不輸入文字的 inputbox（sliderinput、dateinput、timeinput、ipinput）沒有作用。
- **--text=預設顯示內容**: 一開始顯示的字串。<br />
  sliderinput 為目前值,最小值,最大值／dateinput 為年,月,日／timeinput 為時,分,秒／ipinput 為4個數字。由於包含逗號，請像 `"--text=50,0,100"` 一樣將整體以 " 包起來。<br />
  省略時為空白。sliderinput 為0,0,100，dateinput 和 timeinput 為目前的日期時間，ipinput 為0.0.0.0。
- **--placeholder=提示文字 \[2.9.10\]**: 僅在輸入欄為空時以淡色顯示，提示應輸入什麼的字串（相當於 HTML 的 placeholder）。輸入文字後消失，清空後再次顯示。<br />
  與 --text= 不同，不會包含在輸入內容中，也不計入 --limit= 的字數。<br />
  文字顏色可透過 balloon 的 [communicatebox.placeholder.color](../../../descript/balloon/descript-txt/communicatebox.placeholder.color.r.md) 指定。未指定時，使用將輸入欄文字顏色調向背景色並進一步降低飽和度後的顏色。<br />
  適用於 inputbox、passwordinput、textareabox（在 passwordinput 中也會直接顯示，不會遮蔽）。在 textareabox 中以 `\1` 表示換行。
- **--timeout=逾時毫秒數**: 自動關閉輸入框前的時間。省略或指定為零以下時，不會自動關閉。
- **--balloon=ID**: 指定 balloonc?.png/txt 中 ? 位置的 ID，即可使用對應該 ID 的圖片。<br />
  省略時依輸入框種類決定，communicatebox 為1、teachbox 為2、textareabox 為5，其他為3。balloon 沒有該圖片時為0（textareabox 除外。參閱 [`\![open,textareabox]`](bang-open-textareabox-ID.md)）。(SSP 2.6.23)
- **--limit=文字輸入長度限制**: 限制輸入框可輸入的字數。省略或指定為零以下時，不限制字數。
- **--reference=附加資訊**: 將指定的附加資訊加入 OnUserInput 的 Reference3，或以 On 開頭的指定事件的 Reference2 及後續 Reference。重複指定時，依序放入下一個 Reference。省略時不加入。
