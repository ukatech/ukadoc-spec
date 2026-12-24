# windowposition.x,坐标

**カテゴリ:** descript.txt

调整balloon相对于基本位置的x坐标方向位置。<br />
以像素为单位指定数值，或指定关键字。<br />
指定数值时，**无论balloon显示在左侧还是右侧，向右始终为+**。与shell的[balloon.offsetx](../../shell/descript-txt/sakura.balloon.offsetx.md)不同，显示在右侧时符号不会反转，请注意。<br />
使用center（仅SSP中top也相同）可固定在shell的上方中央。<br />
使用bottom（仅SSP）可固定在shell的下方中央。<br />
不接受上述以外的字符串（如left、right、free），这些字符串会被视为0。SSP会在错误日志中输出警告。<br />
此外，仅SSP支持将其写在descript.txt中。

在descript.txt中写入center、top或bottom后，即使在[单独指定](../balloonsoption/caption_override.md)中写入数值，也不会解除居中固定。

**既定値:** 0

**対応:** Materia / SSP / CROW
