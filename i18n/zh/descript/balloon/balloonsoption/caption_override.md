# 通过单独指定进行覆盖

## 工作机制

写在 balloon 的 `descript.txt` 中的设置是所有图像的共通设置。在 `balloons0s.txt` 这样的单独指定文件中写入相同项目时，仅在显示对应图像期间覆盖 `descript.txt` 的设置。其原理与通过 shell 覆盖 ghost 设置的 [shell 覆盖](../../shell/descript-txt/caption_override.md)相同。

SSP 对每张图像按默认值、`descript.txt`、单独指定文件的顺序叠加设置。叠加以项目为单位，而非以文件为单位。单独指定中未写入的项目保留 `descript.txt` 中的值。

![按默认值、descript.txt、balloons2s.txt 的顺序叠加，每个项目使用最上层写入的值。两者都写入的 origin.y 使用单独指定的值，仅在 descript.txt 中写入的 origin.x 使用 descript.txt 的值，两者都未写入的 arrow0.y 使用默认值](../../../assets/image/balloon-override-layer.svg)

上图中的设置写法如下。

descript.txt（仅列出相关行）

```
origin.x,20
origin.y,20
```

balloons2s.txt（仅列出相关行）

```
font.height,10
origin.y,40
```

由于 `origin.x` 和 `origin.y` 是不同的项目，即使单独指定中只写入 `origin.y`，`origin.x` 仍保持 `descript.txt` 中的 20。

## 单独指定的生效范围

单独指定文件仅对名称对应的一张图像生效，不会继承到其他编号的图像或其他角色的图像。

| 文件 | 生效的图像 |
|---|---|
| `balloons0s.txt` | `balloons0.png`（主角色侧） |
| `balloonk0s.txt` | `balloonk0.png`（搭档侧） |
| `balloonp2def0s.txt` | `balloonp2def0.png`（`\p[2]`） |
| `balloonc0s.txt` | `balloonc0.png`（输入框） |

要同时更改朝左的 `balloons0.png` 和朝右的 `balloons1.png` 时，应同时写入 `balloons0s.txt` 和 `balloons1s.txt`。<br />
对于没有搭档侧图像的 balloon，搭档侧也会使用主角色侧的图像及其单独指定设置。

## 写在哪里

建议将所有图像共用的值写在 `descript.txt` 中，将随图像内容或大小而变化的值写在单独指定文件中。

写在 `descript.txt` 中的负坐标会根据各图像的大小，分别从右边缘或下边缘计算位置。即使图像大小不同，只要距边缘的距离相同，就不必在单独指定中重新写入。

## 单独指定中不使用的项目

以下项目是整个 balloon 的设置，即使写在单独指定中也不会使用，应写在 `descript.txt` 中。

- `name` `type` `craftman` `craftmanw` `craftmanurl` `id` `homeurl` `readme` `recommended.ghost` 等表示 balloon 信息的项目
- [dpi](../descript-txt/dpi.md)
- [cursor](../descript-txt/cursor.md)（`mousecursor`）和 `mousecursor.*`。决定选项外观的 `cursor.*`，如 `cursor.style`，也可写在单独指定中
- [use_self_alpha](../descript-txt/use_self_alpha.md) [use_input_alpha](../descript-txt/use_input_alpha.md) [paint_transparent_region_black](../descript-txt/paint_transparent_region_black.md) [overlay_outside_balloon](../descript-txt/overlay_outside_balloon.md)

## 容易出错的地方

### 使用其他项目的值的项目

省略时使用 `font.color` 或 `font.name` 的值的项目中，以下项目的值在读取完 `descript.txt` 时确定。即使在单独指定中更改 `font.color` 或 `font.name`，这些值也不会改变。要更改它们，须在单独指定中写入这些项目。

| 在单独指定中更改的项目 | 不会随之更改的项目 |
|---|---|
| `font.color.*` | [number.font.color](../descript-txt/number.font.color.r.md) [communicatebox.font.color](../descript-txt/communicatebox.font.color.r.md) |
| `font.name` | [number.font.name](../descript-txt/number.font.name.md) [sstpmessage.font.name](../descript-txt/sstpmessage.font.name.md) [communicatebox.font.name](../descript-txt/communicatebox.font.name.md) |
| `font.height` `font.bold` 等颜色以外的 `font.*` | [disable.font](../descript-txt/disable.font.md) 的对应项目 |

### 颜色

r、g、b 也是不同的项目，因此对于写在 `descript.txt` 中的颜色，也可以在单独指定中只更改一个分量。在单独指定中首次写入未在 `descript.txt` 中设置的颜色时，应[写全 r、g、b 三个分量](../descript-txt/introduction_descript.txt.md#色の既定値)。

### 竖排

即使仅在单独指定中将 [vertical](../descript-txt/vertical.md) 设为 1，[位置的默认值](../descript-txt/introduction_descript.txt.md#位置の既定値)也不会切换为竖排用值，仍保持横排用值。`origin` `validrect` `arrow0` `arrow1` 等位置也应写在单独指定中。

### 固定到中央

在 `descript.txt` 的 [windowposition.x](../descript-txt/windowposition.x.md) 中写入 `center` `top` `bottom` 时，即使在单独指定中写入数值，也不会解除固定到中央的设置。若只想将部分图像固定到中央，应在 `descript.txt` 中写入数值，并在要固定的图像的单独指定中写入 `center` 等值。

### 图像文件名

对于 [arrow.filename](arrow.filename.md) 等 `*.filename`，写在 `descript.txt` 中的名称不会被单独指定继承。如果未在单独指定中写入，则按各图像的默认名称查找（搭档侧为 `arrowk` 等）。找不到该图像时，使用 `descript.txt` 中指定名称的图像。

### 多行输入框

`balloonc5.png` 的 `communicatebox.x` `y` `width` `height` 不继承 `descript.txt` 中的值。参见 [balloons\*s.txt/balloonk\*s.txt](balloons-s-txt-balloonk-s-txt.md)。

### 停止覆盖并恢复默认值

无法通过单独指定将 `descript.txt` 中的设置恢复为“未写入”状态。要恢复默认值，应在单独指定中写入与默认值相同的值。
