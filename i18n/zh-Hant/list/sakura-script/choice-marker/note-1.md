# 補充說明

## 指定形狀的方法

- **square**: 顯示矩形。
- **underline**: 顯示底線。
- **square+underline**: 顯示矩形與底線。
- **none**: 不顯示。
- **default**: 還原為 balloon 設定的預設值。

## 指定文字顏色的方法

基本上與 HTML、CSS 的顏色表示方式相似。<br />
\[2.8.93\] 不符合以下任何一種格式的值（例如非數值的 R,G,B、包含非十六進位字元的顏色代碼）會被忽略。先前有時會將其視為黑色。

- **R,G,B**: 分別以 0～255 的十進位數值表示紅、綠、藍三原色的亮度，並以逗號分隔。<br />
  0,0,0 表示黑色，255,255,255 表示白色。
- **R%,G%,B%**: 分別以 0～100% 的百分比表示紅、綠、藍三原色的亮度，並以逗號分隔。<br />
  0%,0%,0% 表示黑色，100%,100%,100% 表示白色。
- **十六進位顏色代碼**: 如 #07f，在「#」後將紅、綠、藍三原色的亮度以*十六進位*表示並串接。<br />
  紅、綠、藍各以 2 位數表示，合計 6 位數；或各以 1 位數表示，合計 3 位數。<br />
  十六進位的英文字母可使用大寫或小寫。<br />
  #000000 或 #000 表示黑色，#ffffff 或 #fff 表示白色。
- **預先定義的關鍵字**: 可使用 red、white、black 等表示顏色名稱的關鍵字（全部為小寫）指定。<br />
  對於所謂的 X11 color 與 W3C color 定義不同的顏色（green、gray 等），採用 W3C color 的定義。<br />
  色票：[CSS Color Module Level 3 Extended color keywords](http://www.w3.org/TR/css3-color/#svg-color)（外部連結）
- **default**: 在顏色指定部分寫入 default，可將指定文字還原為該文字的預設顏色。<br />
  預設顏色為 balloon 的 descript.txt 中定義的顏色等（未定義時為黑色）。
- **disable**: 在顏色指定部分寫入 disable，可設定為停用顯示用的顏色。
- **default.anchor**: 在顏色指定部分指定 default.anchor，可將指定文字的顏色變更為選取時錨點的預設文字顏色。<br />
  \[2.5.76 - 可用於一般字串\]
- **default.anchornotselect**: 在顏色指定部分指定 default.anchornotselect，可將指定文字的顏色變更為未選取時錨點的預設文字顏色。<br />
  \[2.5.76 - 可用於一般字串\]
- **default.anchorvisited**: 在顏色指定部分指定 default.anchorvisited，可將指定文字的顏色變更為已造訪錨點的預設文字顏色。<br />
  \[2.5.76 - 可用於一般字串\]
- **default.cursor**: *※僅可用於指定選項、錨點的文字顏色*。<br />
  在顏色指定部分指定 default.cursor，可將指定文字的顏色變更為選取時選項的預設文字顏色。
- **default.cursornotselect**: *※僅可用於指定選項、錨點的文字顏色*。<br />
  在顏色指定部分指定 default.cursornotselect，可將指定文字的顏色變更為未選取時選項的預設文字顏色。
- **default.plain**: *※僅可用於指定選項、錨點的文字顏色*。<br />
  在顏色指定部分指定 default.plain，可將指定文字的顏色變更為一般文字的預設文字顏色。
