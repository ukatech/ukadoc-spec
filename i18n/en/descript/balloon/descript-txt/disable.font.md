# disable.font.(font definition),(value)

**カテゴリ:** descript.txt

Defines light-colored text indicating that an operation is disabled. Use it with `\f[disable]` (or `\f[color,disable]`, etc.).<br />
For "font definition", any definition beginning with font. can be specified as is, using the same syntax.<br />
Example: disable.font.color

**既定値:** For disable.font.color, (the dominant color of the balloon image × 2 + [font.color](font.color.r.md)) ÷ 3. For others, the value of the corresponding item beginning with font.

**対応:** SSP 2.5.51
