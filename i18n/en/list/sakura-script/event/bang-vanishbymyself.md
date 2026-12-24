# `\![vanishbymyself]`

**カテゴリ:** Event command

Uninstalls the current ghost without a vanish instruction.<br />
Use with caution: it executes immediately without a confirmation dialog.<br />
Whether deletion occurs depends on the user's SSP settings.

SSP supports the following options. If omitted, the ghost is deleted without confirmation, and SSP chooses the ghost to switch to.<br />
`\![vanishbymyself,ゴースト名]` Specifies the ghost to switch to after deletion (if not found, SSP automatically selects one as appropriate).<br />
`\![vanishbymyself,--option=query]` 2.5.82 : Displays a deletion confirmation dialog, as when executed from the menu.

**対応:** Materia / SSP / Ninix

## 記述例

```
自分自身を削除。Send Boxからのサンプル入力での実行時は要注意。\![vanishbymyself]
```
