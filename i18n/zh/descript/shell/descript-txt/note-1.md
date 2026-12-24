# 补充说明

## surface 的位置信息

- **top**: 贴靠顶部显示。
- **bottom**: 贴靠底部显示。
- **free**: 自由移动。
- **osuwari,选项,…**: \[SSP 2.9.33\] 跟随其他窗口或屏幕的矩形区域（坐靠）。选项与[`\![set,alignmenttodesktop,osuwari,…]`](../../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md)相同，以逗号分隔的 `--名前=値` 形式排列。示例：`sakura.seriko.alignmenttodesktop,osuwari,--target=active,--origin=tr,--x=-20,--y=-90,--xmove,--area=workarea,--side=bottom`

## balloon 的位置信息

- **none**: 自动调整。如果 balloon 的[windowposition.x](../../balloon/descript-txt/windowposition.x.md)为 center（top）或 bottom，则遵循该设置；如果为数值，则 shell 的 X 坐标在屏幕中心左侧时显示在右侧，在右侧时显示在左侧。
- **left**: 始终显示在左侧。
- **right**: 始终显示在右侧。
- **top / center**: 始终显示在头顶（居中）。 \[SSP\]
- **bottom**: 始终显示在脚边（居中）。 \[SSP\]

## 菜单图像的位置指定

以“靠齐方向+重复（平铺）指定”的形式指定。<br />
示例：lefttop<br />
示例：leftbottom+repeat-x+repeat-y

- **lefttop**: \[background/foreground\]靠齐左上角。
- **centertop**: \[background/foreground\]靠齐上边缘中央。 \[SSP\]
- **righttop**: \[background/foreground\]靠齐右上角。
- **leftbottom**: \[background/foreground\]靠齐左下角。 \[SSP\]
- **centerbottom**: \[background/foreground\]靠齐下边缘中央。 \[SSP\]
- **rightbottom**: \[background/foreground\]靠齐右下角。 \[SSP\]

- **top**: \[sidebar\]靠齐上边缘。
- **bottom**: \[sidebar\]靠齐下边缘。

- **+repeat-x**: \[background/foreground\]在水平方向重复（平铺）显示图像。 \[SSP 2.5.39\]
- **+repeat-y**: \[background/foreground/sidebar\]在垂直方向重复（平铺）显示图像。 \[SSP 2.5.39\]

## 替换为标准菜单的条件

在 SSP 中，满足以下任一条件时，使用 `descript.txt` 中的菜单设置。

- 背景图像（menu.background.bitmap.filename）和选中图像（menu.foreground.bitmap.filename）均存在
- 背景图像和选中图像均不存在，且同时指定了[menu.background.color](menu.background.color.md)和[menu.foreground.color](menu.foreground.color.md)
- 侧边栏图像不存在，且指定了[menu.sidebar.color](menu.sidebar.color.md)

如果均不满足，且未在 SHIORI Resource 中定义菜单，则替换为 baseware 的标准菜单。此时，不仅图像，图像的位置、文字颜色和分隔线颜色也会变为标准设置，不使用 `descript.txt` 中的指定。

## 关于图标边框颜色的亮度调整

通过 sakura(kero/char\*).icon.frame.color.(r/g/b) 指定的颜色不会直接用作 backlog（发言历史）窗口的边框颜色。<br />
显示前会根据深色模式或浅色模式等窗口 UI 配色，对亮度进行增减运算。<br />
因此，建议尽量指定接近纯原色的值。（例如：要设为红色时，可使用 RGB＝255,0,0）
