# `\![set,zorder,スコープID,スコープID,...]`

**カテゴリ:** Surface command

Arranges the windows of the specified scopes from front to back in the order listed from left to right.<br />
Example: `\![set,zorder,1,0]` ensures that `\1` is always displayed in front of the `\0` window.

To control the Z-order including balloons, follow these examples.<br />
Example: `\![set,zorder,balloon1,surface1,balloon0,surface0]`<br />
Example (shorthand): `\![set,zorder,b1,s1,b0,s0]`<br />
This strictly controls the order as follows: `\1` balloon, `\1` character image, `\0` balloon, `\0` character image.

Multiple groups can be created by executing the tag multiple times with different scope IDs.<br />
For example, executing `\![set,zorder,1,0]` and `\![set,zorder,3,2]` displays `\1` in front of `\0` and `\p[3]` in front of `\p[2]`.<br />
The same applies to the notation that includes balloons.

There is no limit to the number of scope IDs, but specifying many makes it somewhat slower, so around 2–3 are recommended.<br />
Executing the tag with a scope ID that is already grouped causes an error. To change the grouping, use the `\![reset]` tag first and try again.

To place only certain characters at the front or back, add `front` or `back` before their scope IDs. This avoids listing every character in a ghost with many characters.<br />
Example: `\![set,zorder,front,0]` displays `\0` in front of all other characters.<br />
Example: `\![set,zorder,back,3]` displays `\p[3]` behind all other characters.<br />
When multiple scope IDs are specified, they are arranged from front to back in the order listed. `front` and `back` can be used together.<br />
Example: `\![set,zorder,front,1,0,back,3,2]` arranges characters from front to back as `\1`, `\0`, (all other characters), `\p[3]`, and `\p[2]`.

When `front` or `back` is specified, the remaining characters are arranged with lower scope IDs closer to the front.<br />
`front` and `back` can each be executed multiple times. Each execution appends the specified IDs to the corresponding list. Specifying an existing scope ID again moves it to the new position. An ID cannot be specified in both lists; the later specification takes precedence.<br />
As with the notation that lists only scope IDs, balloons are arranged in front of the foremost character.<br />
`front` and `back` cannot be combined with the notation that lists only scope IDs or the s,b notation. The later execution switches to its notation and discards the previous specification.

Effective until the ghost exits.

**対応:** SSP 2.3.77/2.7.34 (s,b notation)/2.9.35 (front,back notation)

## 記述例

```sakurascript
\![set,zorder,1,0]相方側が、必ず本体側の手前に表示される。
```
