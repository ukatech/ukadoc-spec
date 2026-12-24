# origin.x,coordinate [\*1](../index.md#balloon設定)

**カテゴリ:** descript.txt

X-coordinate of the text starting position.<br />
In vertical writing ([vertical](vertical.md) is 1), it indicates the *right edge* of the first column.<br />
This is usually left unspecified, relying on the validrect definition instead.

**既定値:** 14 (-14 in vertical writing). If that position is outside the [validrect](validrect.left.md) area, it is moved to the edge of the area. If only origin.y is specified in horizontal writing, [validrect.left](validrect.left.md)

**対応:** Materia / SSP / CROW
