# uuid

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md) / [Shell 信息](../type/shell-info.md) / [Balloon 信息](../type/balloon-info.md) / [Headline 信息](../type/headline-info.md) / [Plugin 信息](../type/plugin-info.md)

目标的 UUID。SSP 按照 [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 的步骤，仅使用本地信息计算，不访问网络。

1. 选择 `uuidvalue`。
   - 如果有 metainfo 文件夹，则使用其 URL，即 descript.txt 中 [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) 的值；如果没有该值，则使用从 [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) 导出的 URL（默认分支视为 `master`）。
   - 如果没有，则使用 descript.txt 中的 [homeurl](../../../../descript/ghost/descript-txt/homeurl.md)（不转换 URL）。与 `homeurl` 属性不同，不使用从 var.txt 或 SHIORI 获取的值，以避免使用网络或其他进程，并确保值不会随时间变化。
   - 如果仍然没有，则使用名称（`name`）。
2. 如果 descript.txt 中有 [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md)，则将其内容附加到 `uuidvalue` 后面。
3. 将 `uuidvalue` 编码为 UTF-8（末尾不添加换行），计算 MD5，再将得到的二进制数据编码为 base64。

例如，由 `https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/` 生成的 UUID 为 `R5dVNluBvKjtQqjP0dAuoA==`。

由于不会读取 metainfo 文件夹，因此不会反映 `jump_to.txt` 指定的迁移或过去的 UUID。<br />
当 `uuidvalue` 为空（也没有名称）时，获取失败。

在 [ghostlist](../ghostlist.md)、[balloonlist](../balloonlist.md)、[activeghostlist](../activeghostlist.md) 的括号中，可以用此 UUID 代替名称。也可用于指定 SSTP 的目标（[ReceiverGhostUUID](../../../../spec/sstp/req_res.md)、[IfGhost](../../../../spec/sstp/method_send.md)）。

在接收 ghost、balloon、shell、plugin 名称的 Sakura Script（`\![change,ghost,...]`、`\![call,ghost,...]`、`\![change,shell,...]`、`\![change,balloon,...]`、`\![raiseother,...]`、`\![notifyother,...]`、`\![raiseplugin,...]`、`\![notifyplugin,...]`、`\![timerraiseother,...]`、`\![timernotifyother,...]`、`\![timerraiseplugin,...]`、`\![timernotifyplugin,...]`）以及启动选项 `--ghost` 中，也可以用 UUID 代替名称。当名称等均不匹配时，仅对符合 UUID 格式（22 个 base64 字符加 `==`）的值进行匹配。

在属性系统中，除了 `ghostlist`、`balloonlist`、`activeghostlist`、`pluginlist`，也可以在 `history.ghost`、`history.balloon`、`history.plugin` 和 `rateofuselist` 的括号中填写 UUID。历史记录和使用统计在内部以名称或路径记录，并非以 UUID 记录（保存格式不变）。使用 UUID 指定时，会从已安装的 ghost 等项目中查找 UUID 匹配的项目，并获取该项目的记录。

在 ghost 的 descript.txt 中的 `balloon`、`recommended.balloon`，以及 balloon 的 descript.txt 中的 `recommended.ghost` 中，也可以用 UUID 代替名称。

plugin 同时具有 descript.txt 中的 `id`（由 plugin 自行确定的 GUID，仍按以往方式作为 ID 进行匹配）和此 `uuid`。两者不同，`id` 不会被 `uuid` 取代。

**対応:** SSP 2.9.35

## 可用的路径

- **Ghost 信息**: `currentghost.uuid` / `ghostlist.current.uuid` / `ghostlist(Emily/Phase4.5).uuid` / `ghostlist.index(0).uuid` / `activeghostlist.current.uuid` / `activeghostlist(Emily/Phase4.5).uuid` / `activeghostlist.index(0).uuid` / `history.ghost(Emily/Phase4.5).uuid` / `history.ghost.index(0).uuid`
- **Shell 信息**: `currentghost.shelllist.current.uuid` / `currentghost.shelllist(master).uuid` / `currentghost.shelllist.index(0).uuid`
- **Balloon 信息**: `currentghost.balloon.uuid` / `balloonlist(バルーン名).uuid` / `balloonlist.index(0).uuid` / `history.balloon(バルーン名).uuid` / `history.balloon.index(0).uuid`
- **Headline 信息**: `headlinelist(ヘッドライン名).uuid` / `headlinelist.index(0).uuid` / `history.headline(ヘッドライン名).uuid` / `history.headline.index(0).uuid`
- **Plugin 信息**: `pluginlist(プラグイン名).uuid` / `pluginlist.index(0).uuid` / `history.plugin(プラグイン名).uuid` / `history.plugin.index(0).uuid`
