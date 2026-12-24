# `\f[align,寄せる側]`

**カテゴリ:** Text formatting command

Sets text alignment to right (`\f[align,right]`), center (`\f[align,center]`), or left (`\f[align,left]`).<br />
This setting applies until the next "intentional line break", such as `\n` or `\_l`.<br />
If this command is executed while text or other content is being added, text already added on the same line is also moved.<br />
The alignment returns to left when an `\_l` tag is encountered.<br />
If center alignment is set with `\f[align]` after moving with `\_l`, the text is centered as if indented by the X coordinate of the `\_l` tag.<br />
In vertical writing mode, left means top-aligned, right means bottom-aligned, and center means vertically centered.

Text is left-aligned when this tag is not used.

**対応:** SSP 2.5.31

## 記述例

```sakurascript
\f[align,center]これは中央揃え。\n\f[align,right]これは右揃え。\n\f[align,left]左揃えのつもりが\w9\w9\f[align,right]右揃えに。
```
