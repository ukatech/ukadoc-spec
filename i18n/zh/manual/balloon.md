# balloon

balloon 文件夹中的文件如下。

```filetree
+-(myballoon)
　　+-descript.txt
　　+-readme.txt
　　+-balloons*.png
　　+-balloons*.pna （MATERIA不可）
　　+-balloons*s.txt
　　+-balloonk*.png
　　+-balloonk*.pna （MATERIA不可）
　　+-balloonk*s.txt
　　+-balloonp*def*.png  (SSP 2.5.51～)
　　+-balloonp*def*.pna  (SSP 2.5.51～)
　　+-balloonp*def*s.txt
　　+-balloonc*.png
　　+-balloonc*.pna  (SSP 2.5.37～)
　　+-balloonc*s.txt  (SSP 2.5.37～)
　　+-online*.png
　　+-onlinek*.png  (SSP 2.5.51～)
　　+-onlinep*def*.png  (SSP 2.5.51～)
　　+-sstp.png
　　+-arrow0.png
　　+-arrow1.png
　　+-arrows0.png  (SSP 2.4.78～)
　　+-arrows1.png  (SSP 2.4.78～)
　　+-arrowk0.png  (SSP 2.4.78～)
　　+-arrowk1.png  (SSP 2.4.78～)
　　+-arrowp*def0.png  (SSP 2.5.51～)
　　+-arrowp*def1.png  (SSP 2.5.51～)
　　+-thumbnail.png
　　+-ok_down.png/ok_up.png （SSPのみ）
　　+-cancel_down.png/cancel_up.png （SSPのみ）
　　+-mode_down.png/mode_up.png （SSPのみ）
　　+-sstp_new.png （SSPのみ）
　　+-sstpk_new.png  (SSP 2.5.51～)
　　+-sstpp*def_new.png  (SSP 2.5.51～)
　　+-marker.png （SSPのみ）
　　+-markers.png  (SSP 2.4.78～)
　　+-markerk.png  (SSP 2.4.78～)
　　+-markerp*def.png  (SSP 2.5.51～)
　　+-clickwait.png  (SSP 2.5.54～)
　　+-clickwaits.png  (SSP 2.5.54～)
　　+-clickwaitk.png  (SSP 2.5.54～)
　　+-clickwaitp*def.png  (SSP 2.5.54～)
```

- **[descript.txt](../descript/balloon/index.md)**: 用于识别 balloon 的文件。

  与 ghost 和 shell 的 descript.txt 相比，记述项也更多。

  详情参见[链接页面](../descript/balloon/index.md)。

- **[balloons\*s.txt/balloonk\*s.txt/balloonc\*s.txt](../descript/balloon/balloonsoption/index.md)**: 用于单独设置各个 balloon 的文件。

  为对应 ID 的 surface（如 balloons1.png 对应 balloons1s.txt）准备此文件后，其中的设置会逐项覆盖 descript.txt 中的记述并应用于该 surface（[通过单独指定覆盖](../descript/balloon/balloonsoption/caption_override.md)）。

  可用于仅修改特定 ID 的 surface 设置等情况。

  ※注意文件名中的 s（是 balloons\**s*.txt，而不是 balloons\*.txt）

  现在也可用于输入框。请通过 balloonc\*s.txt 指定。

  详情参见[链接页面](../descript/balloon/balloonsoption/index.md)。

- **readme.txt**: balloon 作者用于记载发布来源等信息的文件。

  可以省略，但如果提供，便可在安装时或从 baseware 的菜单等位置查看。

- **balloons\*.png**: 主角色侧的对话框。

  \* 是作为 balloon 的 surface ID 的数字。

  偶数 ID 是朝左的 balloon，奇数 ID 是朝右的 balloon，两者组成一组。

  通常按下述方式分配，但也可以自由设置。既可以继续添加 4-5、6-7 等组，也可以只使用 0-1。

  - balloons0.png　和　balloons1.png　……　普通对话框（左、右）
  - balloons2.png　和　balloons3.png　……　纵向较长的对话框（左、右）

- **balloons\*.pna**: MATERIA 不支持。

  将灰度 png 图像（黑：透明←→不透明：白）的扩展名改为 pna 后得到的文件。

  为对应 ID 的 png 准备相应的 pna（如 balloons0.png 对应 balloons0.pna），即可将其用作透明度设置。

  SSP 同样可以通过[设置](../descript/balloon/descript-txt/use_self_alpha.md)使用 png 自身的 alpha 通道。

  此文件可以省略。

- **balloonk\*.png**: 搭档侧（或第三个及之后的角色）的对话框。

  基本与 balloons\*.png 相同，但通常高度略小。

  此文件可以省略。省略时使用主角色侧对应 ID 的文件。

- **balloonk\*.pna**: balloons\*.pna 的 balloonk\*.png 版本。说明参见前述 balloons\*.pna。

- **balloonp\*def\*.png**: 第三个及之后角色的对话框。`\p[2]` 对应的 balloon 是 balloonp2def0.png / balloonp2def1.png。

  此文件可以省略。省略时使用 balloonk，如果仍不存在则使用 balloons。

- **balloonp\*def\*.pna**: balloons\*.pna 的 balloonp\*def\*.png 版本。说明参见前述 balloons\*.pna。

- **balloonc\*.png**: balloon 的输入窗口。

  \* 为 0 到 3（SSP 为 4）的数字，各编号的文件对应如下。

  - balloonc0.png　……　Send 框
  - balloonc1.png　……　Communicate 框
  - balloonc2.png　……　Teach 框
  - balloonc3.png　……　Input 框
  - balloonc4.png　……　Address Bar 框（仅限 SSP）
  - balloonc5.png　……　多行输入（Textarea）框（SSP 2.9.10 及以后版本。如果不存在则使用 balloon 本体的图像）

- **balloonc\*.pna**: balloons\*.pna 的输入框版本。

- **online\*.png**: 接收网络信息时显示的图像。

  按编号顺序循环播放动画。

  SSP 可以定义搭档专用（onlinek\*.png）和 `\p[2]` 及之后角色专用（onlinep\*def\*.png）的图像。不存在时使用 online\*.png。

- **arrow\*.png**: 用于滚动文本的图像。

  0 朝上，1 朝下。

  SSP 可以定义主角色和搭档各自专用的图像。详见后文。

- **sstp.png**:

  - 接收 SSTP 并显示发送者信息等内容时
  - 执行 `\![*]` 标签时（SSP 中的 %\* 也一样）

  显示的图像。SSP 可以分别设置专用图像。详见后文。

- **thumbnail.png**: 在菜单树中选择 balloon 时显示的缩略图。

  可使用的图像格式为 png 或 jpg。

  将 png 重命名为 pnr 后，图像左上角 1 个像素（坐标 0,0）的同色区域会变为透明。

  此文件可以省略。

以下为 SSP 专用文件。均可省略。

- **ok_down.png/ok_up.png**: 输入框类窗口的 OK 按钮图像。

- **cancel_down.png/cancel_up.png**: 输入框类窗口的取消按钮图像。

- **mode_down.png/mode_up.png**: 模式切换按钮的图像。

- **sstp_new.png / sstpk_new.png / sstpp\*def_new.png**: 接收 SSTP 并显示发送者信息等内容时使用的图像（与 sstp.png 不同，专用于此用途）。

  sstpk_new 用于搭档，sstpp2def_new 及以后用于 `\p[2]` 及之后的角色。不存在时使用 sstp_new。

- **marker.png / markers.png / markerk.png / markerp\*def.png**: 通过 `\![*]` 标签显示的图像（SSP 中的 %\* 也一样；与 sstp.png 不同，专用于此用途）。

  markers 用于主角色（为兼容旧版本，建议使用 marker 代替），markerk 用于搭档，markerp2def 及以后用于 `\p[2]` 及之后的角色。

- **arrows\*.png / arrowk\*.png / arrowp\*def.png**: 用于滚动文本的图像。仅限 SSP 2.4.78 及以后版本。

  0 朝上，1 朝下。

  arrows 用于主角色（为兼容旧版本，建议使用 arrow 代替），arrowk 用于搭档，arrowp2def 及以后用于 `\p[2]` 及之后的角色。

- **clickwait.png / clickwaits\*.png / clickwaitk\*.png / clickwaitp\*def.png**: 用于表示等待点击（`\x`）的图像。仅限 SSP 2.5.54 及以后版本。

  clickwaits 用于主角色，clickwaitk 用于搭档，clickwaitp2def 及以后用于 `\p[2]` 及之后的角色。
