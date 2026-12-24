# cursor.blendmethod,コマンド

**カテゴリ:** descript.txt

選択肢マーカーのラスタオペレーションコマンド。<br />
noneで無し。<br />
notmaskpenでr2_notmaskpen。<br />
mergepennotでr2_mergepennot。<br />
SSPのみWin32APIのSetROP2関数で使用できる全オペレータが指定可能（参考：[SetROP2関数（外部サイト）](https://learn.microsoft.com/ja-jp/windows/win32/api/wingdi/nf-wingdi-setrop2)）<br />
この場合も「R2\_」を含まず小文字のモード名指定。

**既定値:** notmaskpen

**対応:** Materia / SSP / CROW
