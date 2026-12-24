# menu.sidebar.color,色

**カテゴリ:** descript.txt

オーナードローメニューの、サイドバーの背景色。サイドバー画像([menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md))がなく、[menu.sidebar.text](menu.sidebar.text.md)または[menu.sidebar.width](menu.sidebar.width.md)だけを指定した場合は、サイドバー全体をこの色で塗る。<br />
画像がある場合、SSPではこの指定は使われず、画像が覆わない部分は画像の端の色（左下の隅の色。[menu.sidebar.alignment](menu.sidebar.alignment.md)にbottomと書いた場合は、左上の隅の色）で塗る。<br />
色の指定は色名(`red` など)、`#RRGGBB`、`#RGB`のいずれか(`#`は省略可)。<br />
`menu.sidebar.color.r` / `menu.sidebar.color.g` / `menu.sidebar.color.b` に0～255の数値を書いて、赤・緑・青を別々に指定することもできる。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。

**既定値:** [menu.foreground.color](menu.foreground.color.md)と同じ色

**対応:** SSP
