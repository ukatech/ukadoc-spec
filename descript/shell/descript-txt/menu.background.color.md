# menu.background.color,色

**カテゴリ:** descript.txt

オーナードローメニューの、通常時の項目の背景色。画像([menu.background.bitmap.filename](menu.background.bitmap.filename.md))がない場合に、項目全体をこの色で塗る。<br />
画像がある場合、SSPではこの指定は使われず、画像が覆わない部分は画像の端の色（左下の隅の色。画像を下端に寄せる場合は左上の隅の色）で塗る。<br />
色の指定は色名(`red` など)、`#RRGGBB`、`#RGB`のいずれか(`#`は省略可)。<br />
`menu.background.color.r` / `menu.background.color.g` / `menu.background.color.b` に0～255の数値を書いて、赤・緑・青を別々に指定することもできる。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。

**既定値:** OSのメニュー色

**対応:** SSP
