# 補足

## サーフェスの位置情報

- **top**: 上部に貼り付き表示。
- **bottom**: 下部に貼り付き表示。
- **free**: 自由移動。
- **osuwari,オプション,…**: \[SSP 2.9.33\] 他のウインドウ・画面の矩形に追尾する（お座り）。オプションは[`\![set,alignmenttodesktop,osuwari,…]`](../../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md)と同じ`--名前=値`をカンマで区切って並べる。例：`sakura.seriko.alignmenttodesktop,osuwari,--target=active,--origin=tr,--x=-20,--y=-90,--xmove,--area=workarea,--side=bottom`

## バルーンの位置情報

- **none**: 自動調整。バルーンの[windowposition.x](../../balloon/descript-txt/windowposition.x.md)がcenter（top）かbottomならそれに従い、数値ならshellのX座標が画面中央より左なら右、右なら左に表示。
- **left**: 常に左に表示。
- **right**: 常に右に表示。
- **top / center**: 常に頭上（中央）に表示。 \[SSP\]
- **bottom**: 常に足元（中央）に表示。 \[SSP\]

## メニュー画像の位置指定

寄せる方向のいずれか+繰り返し(タイリング)指定 という形式で指定する。<br />
例：lefttop<br />
例：leftbottom+repeat-x+repeat-y

- **lefttop**: \[background/foreground\]左上端に寄せる。
- **centertop**: \[background/foreground\]上端中央に寄せる。 \[SSP\]
- **righttop**: \[background/foreground\]右上端に寄せる。
- **leftbottom**: \[background/foreground\]左下端に寄せる。 \[SSP\]
- **centerbottom**: \[background/foreground\]下端中央に寄せる。 \[SSP\]
- **rightbottom**: \[background/foreground\]右下端に寄せる。 \[SSP\]

- **top**: \[sidebar\]上端に寄せる。
- **bottom**: \[sidebar\]下端に寄せる。

- **+repeat-x**: \[background/foreground\]横方向に繰り返して（タイリングして）画像を表示する。 \[SSP 2.5.39\]
- **+repeat-y**: \[background/foreground/sidebar\]縦方向に繰り返して（タイリングして）画像を表示する。 \[SSP 2.5.39\]

## 標準のメニューに置き換わる条件

SSPでは、次のどれかを満たすと、`descript.txt`のメニューの設定が使われる。

- 背景の画像（menu.background.bitmap.filename）と選択中の画像（menu.foreground.bitmap.filename）の両方が見つかる
- 背景と選択中の両方の画像がなく、[menu.background.color](menu.background.color.md)と[menu.foreground.color](menu.foreground.color.md)の両方を書いている
- サイドバーの画像がなく、[menu.sidebar.color](menu.sidebar.color.md)を書いている

どれも満たさず、SHIORI Resourceでもメニューを定義していなければ、ベースウェア標準のメニューに置き換わる。このとき、画像だけでなく、画像の位置、文字色、仕切り線の色も標準のものになり、`descript.txt`の指定は使われない。

## アイコン枠色の明度調整について

sakura(kero/char\*).icon.frame.color.(r/g/b)で指定した色は、そのままバックログ(発言履歴)ウィンドウの枠色として使われるわけではない。<br />
ダークモード/ライトモードなど、ウィンドウのUI配色に合わせて明度を上げ下げする演算が加えられた上で表示される。<br />
そのため、指定はできるだけ混じりけのない原色に近い値が望ましい。(例：赤にしたい場合はRGB＝255,0,0など)
