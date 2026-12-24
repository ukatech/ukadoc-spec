# 個別指定による上書き

## 仕組み

バルーンの`descript.txt`に書いた設定は、全ての画像に共通の設定になる。`balloons0s.txt`のような個別指定のファイルに同じ項目を書くと、対応する画像を表示している間だけ、`descript.txt`の設定を上書きする。ゴーストの設定をシェルで上書きする[シェルオーバーライド](../../shell/descript-txt/caption_override.md)と同じ考え方である。

SSPは、画像ごとに、既定値、`descript.txt`、個別指定のファイルの順に設定を重ねる。重ねるのはファイル単位ではなく、項目単位である。個別指定に書いていない項目は、`descript.txt`の値がそのまま残る。

![既定値、descript.txt、balloons2s.txtの順に重ね、項目ごとにいちばん上に書かれている値が使われる。両方に書いたorigin.yは個別指定の値、descript.txtだけに書いたorigin.xはdescript.txtの値、どちらにも書いていないarrow0.yは既定値になる](../../../assets/image/balloon-override-layer.svg)

上の図の設定は、次のように書いたものである。

descript.txt（関係する行だけ）

```
origin.x,20
origin.y,20
```

balloons2s.txt（関係する行だけ）

```
font.height,10
origin.y,40
```

`origin.x`と`origin.y`は別の項目なので、個別指定に`origin.y`だけを書いても、`origin.x`は`descript.txt`の20のままになる。

## 個別指定が効く範囲

個別指定のファイルは、名前の対応する画像1枚だけに効く。ほかの番号の画像や、ほかのキャラクターの画像には引き継がれない。

| ファイル | 効く画像 |
|---|---|
| `balloons0s.txt` | `balloons0.png`（本体側） |
| `balloonk0s.txt` | `balloonk0.png`（相方側） |
| `balloonp2def0s.txt` | `balloonp2def0.png`（`\p[2]`） |
| `balloonc0s.txt` | `balloonc0.png`（入力ボックス） |

左向きの`balloons0.png`と右向きの`balloons1.png`の両方で変えたいときは、`balloons0s.txt`と`balloons1s.txt`の両方に書く。<br />
相方側の画像がないバルーンでは、相方側にも本体側の画像が、その個別指定ごと使われる。

## どちらに書くか

全ての画像で同じにしたい値は`descript.txt`に、画像の絵や大きさによって変わる値は個別指定に書くとよい。

`descript.txt`に書いたマイナスの座標は、画像ごとの大きさに合わせて、それぞれの右端・下端から数えた位置になる。大きさの違う画像があっても、端からの距離が同じなら、個別指定に書き直す必要はない。

## 個別指定では使われない項目

次の項目はバルーン全体の設定で、個別指定に書いても使われない。`descript.txt`に書く。

- `name` `type` `craftman` `craftmanw` `craftmanurl` `id` `homeurl` `readme` `recommended.ghost`など、バルーンの情報を表す項目
- [dpi](../descript-txt/dpi.md)
- [cursor](../descript-txt/cursor.md)（`mousecursor`）と`mousecursor.*`。`cursor.style`など、選択肢の見た目を決める`cursor.*`は個別指定にも書ける
- [use_self_alpha](../descript-txt/use_self_alpha.md) [use_input_alpha](../descript-txt/use_input_alpha.md) [paint_transparent_region_black](../descript-txt/paint_transparent_region_black.md) [overlay_outside_balloon](../descript-txt/overlay_outside_balloon.md)

## 間違えやすいところ

### ほかの項目の値を使う項目

省略すると`font.color`や`font.name`の値を使う項目のうち、次のものは、`descript.txt`を読み終えた時点で値が決まる。個別指定で`font.color`や`font.name`を変えても、これらは変わらない。変えるには、その項目も個別指定に書く。

| 個別指定で変えた項目 | 一緒には変わらない項目 |
|---|---|
| `font.color.*` | [number.font.color](../descript-txt/number.font.color.r.md) [communicatebox.font.color](../descript-txt/communicatebox.font.color.r.md) |
| `font.name` | [number.font.name](../descript-txt/number.font.name.md) [sstpmessage.font.name](../descript-txt/sstpmessage.font.name.md) [communicatebox.font.name](../descript-txt/communicatebox.font.name.md) |
| `font.height` `font.bold`など、色以外の`font.*` | [disable.font](../descript-txt/disable.font.md)の同じ項目 |

### 色

r・g・bも別々の項目なので、`descript.txt`に書いた色は、1つの成分だけを個別指定で変えることもできる。`descript.txt`に書いていない色を個別指定で初めて書くときは、[r・g・bの3つをそろえて書く](../descript-txt/introduction_descript.txt.md#色の既定値)。

### 縦書き

[vertical](../descript-txt/vertical.md)を個別指定だけで1にしても、[位置の既定値](../descript-txt/introduction_descript.txt.md#位置の既定値)は縦書き用に切り替わらず、横書き用のままになる。`origin` `validrect` `arrow0` `arrow1`などの位置も、個別指定に書く。

### 中央への固定

`descript.txt`の[windowposition.x](../descript-txt/windowposition.x.md)に`center` `top` `bottom`を書くと、個別指定に数値を書いても、中央への固定は解除されない。一部の画像だけを中央に固定したいときは、`descript.txt`には数値を書き、固定したい画像の個別指定に`center`などを書く。

### 画像のファイル名

[arrow.filename](arrow.filename.md)などの`*.filename`は、`descript.txt`に書いた名前が個別指定に引き継がれない。個別指定に書かなければ、画像ごとの既定の名前（相方側なら`arrowk`など）で探す。その画像がないときに、`descript.txt`の名前の画像が使われる。

### 複数行の入力ボックス

`balloonc5.png`の`communicatebox.x` `y` `width` `height`は、`descript.txt`の値を引き継がない。[balloons\*s.txt/balloonk\*s.txt](balloons-s-txt-balloonk-s-txt.md)を参照。

### 上書きをやめて既定値に戻す

`descript.txt`の指定を、個別指定から「書かれていない」状態に戻す方法はない。既定値に戻すには、既定値と同じ値を個別指定に書く。
