# `\![anim,offset,ID,x座標,y座標]`

**カテゴリ:** Surface command

Offsets the position of the surface animation identified by ID by the specified coordinates.<br />
Dressup elements can also be offset.

This remains in effect until the surface changes (when `\s[ID]` is executed).

- **ID**: The animation number.
- **x座標**: The number of pixels to offset to the right. Use a negative value for left. The default is 0.
- **y座標**: The number of pixels to offset downward. Use a negative value for up. The default is 0.

**対応:** SSP

## 記述例

```sakurascript
\s[0]\i[300]長いアニメーションを再生中。\![anim,offset,300,40,50]ここで、アニメーションを右に40pixel下に50pixelずらす。
```
