# シェルオーバーライド

## 仕組み

ゴーストの`descript.txt`（`ghost/master/descript.txt`）と、シェルの`descript.txt`（`shell/シェル名/descript.txt`）には、共通して書ける項目がある。ゴースト側に書いたものは全てのシェルに共通の設定になり、シェル側に書いたものはそのシェルを使っている間だけ、ゴースト側の設定を上書きする。これをシェルオーバーライドと呼ぶ。

SSPは、シェルを読み込むときに、既定値、ゴーストの`descript.txt`、シェルの`descript.txt`の順に設定を重ねる。重ねるのはファイル単位ではなく、項目単位である。シェル側に書いていない項目は、ゴースト側の値がそのまま残る。

![既定値、ゴースト、シェルの順に重ね、項目ごとにいちばん上に書かれている値が使われる。両方に書いたsakura.balloon.offsetxはシェルの値、ゴーストだけに書いたsakura.balloon.offsetyはゴーストの値、どちらにも書いていないkero.seriko.defaultsurfaceは既定値になる](../../../assets/image/shell-override-layer.svg)

上の図の設定は、次のように書いたものである。

ghost/master/descript.txt（関係する行だけ）

```
sakura.balloon.offsetx,20
sakura.balloon.offsety,80
```

shell/summer/descript.txt（関係する行だけ）

```
seriko.dpi,120
sakura.balloon.offsetx,-10
```

`offsetx`と`offsety`は別の項目なので、シェル側に`offsetx`だけを書いても、`offsety`はゴースト側の80のままになる。

## どちらに書くか

| 項目 | 書く場所 | 両方に書いたとき |
|---|---|---|
| `shiori` `makoto` `sstp.*` `icon` `install.accept` `name.allowoverride` `seriko.defaultsurfacedirectoryname` など、[ゴーストのdescript.txt](../../ghost/descript-txt/index.md)だけに載っている項目 | ゴースト | - |
| `menu,hidden`と着せ替え（`bindgroup` `bindoption` `menuitem` `menuitemex` `sakura.menu`など） | シェル | 着せ替えは上書きにならず、二重定義のエラーになるものがある。シェル側だけに書く |
| `charset` `type` `name` `id` `craftman` `craftmanw` `craftmanurl` `homeurl` `readme` `metainfo` など | それぞれ | 上書きの関係はない。ゴースト側はゴースト自身の、シェル側はシェル自身の情報になる |
| [balloon](balloon.md) [default.balloon.path](default.balloon.path.md) | どちらでも | シェル側が優先されるが、推奨バルーンやユーザーの選択との順序もある。[balloon](balloon.md)を参照 |
| 「ゴースト側のdescript.txtにも書ける」と記した項目 | どちらでも | シェル側が優先される（このページの説明のとおり） |

全てのシェルで同じにしたい値はゴースト側に、シェルの絵や大きさによって変わる値はシェル側に書くとよい。

## 全体の指定とキャラクターごとの指定

全体の指定（`seriko.alignmenttodesktop`など）と、キャラクターごとの指定（`sakura.seriko.alignmenttodesktop`など）の両方がある項目では、ゴーストとシェルのどちらに書いたかとの組み合わせで優先順位が決まる。項目によって順序が違う。

![seriko.alignmenttodesktopとseriko.overlap.ratioは、シェルのキャラクターごと、シェルの全体、ゴーストのキャラクターごと、ゴーストの全体の順に優先される。balloon.defaultsurfaceは、シェルのキャラクターごと、ゴーストのキャラクターごと、シェルの全体、ゴーストの全体の順に優先される](../../../assets/image/shell-override-order.svg)

- [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md)と[seriko.overlap.ratio](seriko.overlap.ratio.md)は、シェル側に全体の指定を書くと、それより前に読んだキャラクターごとの指定が全て消える。ゴースト側のものだけでなく、同じシェルの`descript.txt`でそれより上の行に書いたものも消えるので、シェル側では全体の指定を先に、キャラクターごとの指定を後に書く。
- [balloon.defaultsurface](balloon.defaultsurface.md)は、キャラクターごとの指定が、ゴースト側に書いたものでも全体の指定より優先される。シェル側で変えるには、キャラクターごとの項目を書く。
- [balloon.dontmove](balloon.dontmove.md)と[balloon.syncscale](balloon.syncscale.md)は、全体とキャラクターごとのどちらかがtrueなら有効になる。ゴースト側に全体のtrueがあるとき、シェル側にキャラクターごとのfalseを書いても無効にはならない。シェル側に`balloon.dontmove,false`のように全体の指定を書く。

## 間違えやすいところ

### バルーンの位置（方向付きの項目）

[sakura.balloon.offsetx](sakura.balloon.offsetx.md)などの、方向を表す1文字（l / r / c / b）が付いた項目は、付かない項目とは別の項目として上書きされる。その後で、方向付きの値があればそちらを使う。

| ゴースト側 | シェル側 | 左に出すときの値 |
|---|---|---|
| `sakura.balloon.offsetx,20` | `sakura.balloon.offsetx,-10` | -10 |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetx,-10` | 20（ゴースト側の`offsetxl`が残っている） |
| `sakura.balloon.offsetxl,20` | `sakura.balloon.offsetxl,-10` | -10 |

ゴースト側に方向付きの項目を書いたら、シェル側でも同じ方向の項目を書く。

### 名前

シェル側の`sakura.name` `kero.name` `char*.name` `sakura.name2` `sakura.friend.name`は、ゴースト側の[name.allowoverride](../../ghost/descript-txt/name.allowoverride.md)が0だと使われない。

### 既定の位置

`sakura.defaultx`と`sakura.defaultleft`のように、同じ軸を指定する2つの項目は、まとめて上書きされる。シェル側にどちらか一方でも書けば、ゴースト側の指定は両方とも使われない。さらに、[同じ名前のSHIORI Resource](../../../list/shiori-resource/ghost/sakura.defaultx.md)で値を返すと、どちらの`descript.txt`よりもそれが優先される。

### 上書きをやめて既定値に戻す

ゴースト側の指定を、シェル側から「書かれていない」状態に戻す方法はない。既定値に戻すには、既定値と同じ値をシェル側に書く（`sakura.balloon.offsetx,0`など）。<br />
既定の位置（`sakura.defaultx`など）のように、「書かれていない」ことに意味があって同じ動作になる値がない項目は、シェル側から取り消せない。シェルごとに変えたい場合は、ゴースト側には書かないでおく。

## ファイル名を書く項目

画像やカーソルのファイル名を書く項目は、ゴースト側に書いた場合も、まずシェルのフォルダ、次に`ghost/master`の順にファイルを探す。そのため、ゴースト側に`mousecursor.hand,hand.cur`と書いておき、特別なカーソルを使うシェルのフォルダにだけ別の`hand.cur`を置く、という使い方もできる。

## surfaces.txtとの関係

`balloon.offsetx`と`balloon.offsety`は、[surfaces.txt](../../shell-surfaces/surface-brace/sakura.balloon.offsetx.md)でサーフェスごとにも指定できる。そのサーフェスを表示している間は、どちらの`descript.txt`よりも`surfaces.txt`の指定が優先される。
