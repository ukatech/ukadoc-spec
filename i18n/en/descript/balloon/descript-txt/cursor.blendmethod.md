# cursor.blendmethod,command

**カテゴリ:** descript.txt

The raster operation command for the choice marker.<br />
none specifies no operation.<br />
notmaskpen specifies r2_notmaskpen.<br />
mergepennot specifies r2_mergepennot.<br />
SSP supports all operators available to the Win32API SetROP2 function (see: [SetROP2 function (external site)](https://learn.microsoft.com/ja-jp/windows/win32/api/wingdi/nf-wingdi-setrop2)).<br />
In this case, specify the mode name in lowercase without the "R2\_" prefix.

**既定値:** notmaskpen

**対応:** Materia / SSP / CROW
