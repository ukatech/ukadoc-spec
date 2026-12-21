# uuid

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md) / [Shell information](../type/shell-info.md) / [Balloon information](../type/balloon-info.md) / [Headline information](../type/headline-info.md) / [Plugin information](../type/plugin-info.md)

The UUID of the target. SSP calculates it using only locally available information, following the [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) procedure. It does not access the network.

1. Choose `uuidvalue`.
   - If there is a metainfo folder, use its URL: the value of [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) in descript.txt, or, if absent, the URL derived from [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) (assuming `master` is the default branch).
   - Otherwise, use [homeurl](../../../../descript/ghost/descript-txt/homeurl.md) in descript.txt (without transforming the URL). Unlike the `homeurl` property, values from var.txt or SHIORI are not used. This avoids using the network or another process and ensures the value does not change over time.
   - If that is also absent, use the name (`name`).
2. If [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) is present in descript.txt, append its contents to `uuidvalue`.
3. Encode `uuidvalue` as UTF-8 (without appending a newline), compute its MD5 hash, and encode the resulting binary as base64.

For example, the UUID generated from `https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/` is `R5dVNluBvKjtQqjP0dAuoA==`.

The metainfo folder is not accessed, so relocations via `jump_to.txt` and past UUIDs are not reflected.<br />
Retrieval fails if `uuidvalue` is empty (there is no name either).

In the parentheses of [ghostlist](../ghostlist.md), [balloonlist](../balloonlist.md), and [activeghostlist](../activeghostlist.md), this UUID can be used instead of a name. It can also be used to specify an SSTP recipient ([ReceiverGhostUUID](../../../../spec/sstp/req_res.md), [IfGhost](../../../../spec/sstp/method_send.md)).

A UUID can also be used instead of a name in Sakura Script commands that accept ghost, balloon, shell, or plugin names (`\![change,ghost,...]`, `\![call,ghost,...]`, `\![change,shell,...]`, `\![change,balloon,...]`, `\![raiseother,...]`, `\![notifyother,...]`, `\![raiseplugin,...]`, `\![notifyplugin,...]`, `\![timerraiseother,...]`, `\![timernotifyother,...]`, `\![timerraiseplugin,...]`, `\![timernotifyplugin,...]`) and in the `--ghost` startup option. If the value does not match a name or similar identifier, it is checked against UUIDs only if it has the UUID format (22 base64 characters followed by `==`).

In the property system, a UUID can be used inside the parentheses of `ghostlist`, `balloonlist`, `activeghostlist`, and `pluginlist`, as well as `history.ghost`, `history.balloon`, `history.plugin`, and `rateofuselist`. History and usage statistics are internally recorded by name or path, not by UUID (the storage format is unchanged). When a UUID is specified, the installed ghosts and other items are searched for a matching UUID, and that item's records are retrieved.

A UUID can also be used instead of a name in `balloon` and `recommended.balloon` in a ghost's descript.txt, and in `recommended.ghost` in a balloon's descript.txt.

Plugins have both an `id` in descript.txt (a GUID chosen by the plugin itself, matched as an ID as before) and this `uuid`. They are distinct, and `id` is not replaced by `uuid`.

**対応:** SSP 2.9.35

## Available paths

- **Ghost information**: `currentghost.uuid` / `ghostlist.current.uuid` / `ghostlist(Emily/Phase4.5).uuid` / `ghostlist.index(0).uuid` / `activeghostlist.current.uuid` / `activeghostlist(Emily/Phase4.5).uuid` / `activeghostlist.index(0).uuid` / `history.ghost(Emily/Phase4.5).uuid` / `history.ghost.index(0).uuid`
- **Shell information**: `currentghost.shelllist.current.uuid` / `currentghost.shelllist(master).uuid` / `currentghost.shelllist.index(0).uuid`
- **Balloon information**: `currentghost.balloon.uuid` / `balloonlist(バルーン名).uuid` / `balloonlist.index(0).uuid` / `history.balloon(バルーン名).uuid` / `history.balloon.index(0).uuid`
- **Headline information**: `headlinelist(ヘッドライン名).uuid` / `headlinelist.index(0).uuid` / `history.headline(ヘッドライン名).uuid` / `history.headline.index(0).uuid`
- **Plugin information**: `pluginlist(プラグイン名).uuid` / `pluginlist.index(0).uuid` / `history.plugin(プラグイン名).uuid` / `history.plugin.index(0).uuid`
