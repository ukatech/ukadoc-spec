# shell 覆盖

## 工作机制

ghost的`descript.txt`（`ghost/master/descript.txt`）和shell的`descript.txt`（`shell/シェル名/descript.txt`）中有一些共同的配置项。写在ghost侧的配置对所有shell生效，写在shell侧的配置仅在使用该shell时覆盖ghost侧的设置。这称为shell 覆盖。

SSP加载shell时，依次叠加默认值、ghost的`descript.txt`和shell的`descript.txt`中的设置。叠加以配置项而非文件为单位。shell侧未指定的配置项保留ghost侧的值。

![按默认值、ghost、shell的顺序叠加，每个配置项使用最上层指定的值。两侧均指定的sakura.balloon.offsetx使用shell的值，仅ghost指定的sakura.balloon.offsety使用ghost的值，两侧均未指定的kero.seriko.defaultsurface使用默认值](../../../assets/image/shell-override-layer.svg)

上图中的设置如下所示。

ghost/master/descript.txt（仅列出相关行）

```
sakura.balloon.offsetx,20
sakura.balloon.offsety,80
```

shell/summer/descript.txt（仅列出相关行）

```
seriko.dpi,120
sakura.balloon.offsetx,-10
```

`offsetx`和`offsety`是不同的配置项，因此即使shell侧只指定`offsetx`，`offsety`仍保留ghost侧的80。

## 写在哪一侧

| 配置项 | 位置 | 两侧均有指定时 |
|---|---|---|
| `shiori` `makoto` `sstp.*` `icon` `install.accept` `name.allowoverride` `seriko.defaultsurfacedirectoryname` 等仅列在[ghost的descript.txt](../../ghost/descript-txt/index.md)中的配置项 | ghost | - |
| `menu,hidden`和dressup（`bindgroup` `bindoption` `menuitem` `menuitemex` `sakura.menu`等） | shell | dressup不会被覆盖，部分配置项会导致重复定义错误。仅写在shell侧 |
| `charset` `type` `name` `id` `craftman` `craftmanw` `craftmanurl` `homeurl` `readme` `metainfo` 等 | 各自的文件 | 不存在覆盖关系。ghost侧指定ghost自身的信息，shell侧指定shell自身的信息 |
| [balloon](balloon.md) [default.balloon.path](default.balloon.path.md) | 任意一侧 | shell侧优先，但还受推荐balloon和用户选择的优先顺序影响。参见[balloon](balloon.md) |
| 标注为“也可写在ghost侧的descript.txt中”的配置项 | 任意一侧 | shell侧优先（如本页所述） |

建议将所有shell共用的值写在ghost侧，将随shell的图像或大小变化的值写在shell侧。

## 全局指定与按角色指定

对于同时支持全局指定（如`seriko.alignmenttodesktop`）和按角色指定（如`sakura.seriko.alignmenttodesktop`）的配置项，优先级由指定方式及其所在的ghost或shell侧共同决定。不同配置项的顺序不同。

![seriko.alignmenttodesktop和seriko.overlap.ratio的优先顺序为：shell按角色指定、shell全局指定、ghost按角色指定、ghost全局指定。balloon.defaultsurface的优先顺序为：shell按角色指定、ghost按角色指定、shell全局指定、ghost全局指定](../../../assets/image/shell-override-order.svg)

- 对于[seriko.alignmenttodesktop](seriko.alignmenttodesktop.md)和[seriko.overlap.ratio](seriko.overlap.ratio.md)，在shell侧写入全局指定时，之前读取的所有按角色指定都会被清除。不仅ghost侧的指定会被清除，同一shell的`descript.txt`中写在其上方的指定也会被清除，因此在shell侧应先写全局指定，再写按角色指定。
- 对于[balloon.defaultsurface](balloon.defaultsurface.md)，按角色指定的值即使写在ghost侧，也优先于全局指定。要在shell侧更改，需写入按角色指定的配置项。
- 对于[balloon.dontmove](balloon.dontmove.md)和[balloon.syncscale](balloon.syncscale.md)，全局指定和按角色指定中只要有一个为true就会生效。ghost侧的全局指定为true时，即使在shell侧将按角色指定设为false也无法禁用。应在shell侧写入`balloon.dontmove,false`这样的全局指定。

## 容易出错的地方

### balloon位置（带方向的配置项）

[sakura.balloon.offsetx](sakura.balloon.offsetx.md)等带有表示方向的单个字符（l / r / c / b）的配置项，与不带方向的配置项分别覆盖。之后，如果存在带方向的值，则使用该值。

| ghost侧 | shell侧 | 显示在左侧时的值 |
|---|---|---|
| `sakura.balloon.offsetx,20` | `sakura.balloon.offsetx,-10` | -10 |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetx,-10` | 20（ghost侧的`offsetxl`仍然保留） |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetxl,-10` | -10 |

如果在ghost侧写入带方向的配置项，也应在shell侧写入相同方向的配置项。

### 名称

如果ghost侧的[name.allowoverride](../../ghost/descript-txt/name.allowoverride.md)为0，则不使用shell侧的`sakura.name` `kero.name` `char*.name` `sakura.name2` `sakura.friend.name`。

### 默认位置

`sakura.defaultx`和`sakura.defaultleft`等指定同一轴的两个配置项会一起被覆盖。只要在shell侧写入其中任意一项，ghost侧的两项指定均不再使用。此外，如果通过[同名的SHIORI Resource](../../../list/shiori-resource/ghost/sakura.defaultx.md)返回值，该值优先于两个`descript.txt`中的指定。

### 停止覆盖并恢复默认值

无法从shell侧将ghost侧的指定恢复为“未指定”状态。要恢复默认值，请在shell侧写入与默认值相同的值（如`sakura.balloon.offsetx,0`）。<br />
对于默认位置（如`sakura.defaultx`）等“未指定”有特殊含义且不存在行为相同的值的配置项，无法从shell侧撤销。若需按shell分别更改，请不要在ghost侧指定。

## 指定文件名的配置项

对于指定图像或光标文件名的配置项，即使写在ghost侧，也会先在shell文件夹中查找文件，再查找`ghost/master`。因此，可以在ghost侧写入`mousecursor.hand,hand.cur`，然后仅在使用特殊光标的shell文件夹中放置另一个`hand.cur`。

## 与surfaces.txt的关系

`balloon.offsetx`和`balloon.offsety`也可在[surfaces.txt](../../shell-surfaces/surface-brace/sakura.balloon.offsetx.md)中按surface指定。显示该surface期间，`surfaces.txt`中的指定优先于两个`descript.txt`中的指定。
