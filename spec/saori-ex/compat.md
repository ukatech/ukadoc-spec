# 互換モジュール

SSPはよく使われていた次のSAORI DLLの互換の機能を内蔵しています。ゴーストがこれらのDLLをloadすると、SSPはDLLを読まずに内蔵の機能に差し替えます（ファイル名で判定します）。<br />
\[SSP 2.9.13\] これらはDirect SSTPからも、DLL名から`.dll`を除いた名前（`Module: string`など）で呼べます。引数と戻り値は原作のSAORIのままです。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` `freeze` `bln`（`osuwari`は \[SSP 2.9.33\]、`freeze`と`bln`は \[SSP 2.9.53\]）

\[SSP 2.9.40\] 互換モジュールの名前は、[internal_system](internal_system/index.md)の[ListModulesCompat](internal_system/internal_system.ListModulesCompat.md)で、命令名は[ListFunctions](internal_system/internal_system.ListFunctions.md)で、Direct SSTPから調べられます。

\[SSP 2.9.40\] `dsaudio`は、これらと違ってDLLのloadを内蔵の機能に差し替えません。Direct SSTPから`Module: dsaudio`で呼ぶときだけ使えます（ゴーストが`dsaudio.dll`を持っていれば、本物のDLLが読まれます）。

- Direct SSTPには`load` / `unload`が無いので、ゴーストごとに状態を持つもの（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio` / `freeze` / `bln`）は、そのゴーストの最初の呼び出しで用意し、ゴーストの終了（SHIORIの再読み込みを含む）で捨てます。DLLとしてloadしたものとは状態を共有しません。
- ゴーストなしの呼び出しでは、ゴーストに依存する処理（`httpc`の取得・保存と`bg`、`hanayu`の`show`、`mciaudio`の`load` / `play` / `loop` / `stop`、`dsaudio`の`load` / `play`、`bln`の表示）は400（`ghost required`）になります。
- `houchi`はloadしたときに働くものなので、Direct SSTPから呼んでも何も起きません。
- Direct SSTPの要求はSSPの主スレッドで処理されるので、`httpc`の取得は`bg`を付けて行ってください（付けないと、取得の間SSPの画面が止まります）。

## osuwari \[SSP 2.9.33\]

ukiya氏の`Osuwari.dll`の互換です。ゴーストのウインドウを、前面のウインドウ・指定したウインドウ・画面の矩形に追尾させます（[`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md)と同じ処理で、オプションの意味もそちらに書いてあります）。引数は原作と同じ位置引数です。

- `START`: `Argument1`から順に、制御対象のHWND / 追尾対象（`ACTIVE` `FIX` `@タイトル` `#ハンドル`） / 原点（`TL` `TR` `BL` `BR`） / xのずれ / yのずれ / 更新間隔（ミリ秒。0は100） / (省略可)オプション（`XMOVE` `YMOVE` `NOCLIP` `BACK`をスペース区切り。`BACK`は対象のウインドウのすぐ奥に座ります。原作にはありません） / (省略可)座れないときの指定（`DESKTOP` `WORKAREA`と、`CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`をスペース区切り） / (省略可)見切れマージン（`左_上_右_下`）。
  - 7つめの引数以降を省略すると、前回の`START`の値を引き継ぎます。原作と同じ動作です。`\![set,alignmenttodesktop,osuwari,…]`のほうは、省略したオプションを毎回既定値にします（引き継ぎません）。
  - 制御対象のHWNDは、`OnHWND`イベント（`hwnd`）で通知される、**そのゴーストのキャラクターのウインドウ**だけを指定できます。他のウインドウは動かしません（見つからなければ500）。
- `STOP`: SAORIが設定したお座りを止め、アラインをゴースト・シェルの既定（`descript.txt`）へ戻します。`descript.txt`の既定がosuwariなら、osuwariに座り直します。`\![set,alignmenttodesktop,osuwari,…]`で設定したものは止めません。SAORIのアンロード（SHIORIの再読み込みを含む）でも止まります。
- 成功は204、引数が足りない・解釈できないときは400、制御対象のHWNDが見つからないときは500（`source window is not exist`）です。
- 原作との違いは次のとおりです。
  - ウインドウの矩形は、見た目の枠で測ります。
  - 基準とする画面は、対象のウインドウがあるモニタです（見切れは全モニタを合わせた領域で判定します）。
  - `DESKTOP`を指定したときに`side`が常に`TOP`になる原作の不具合はありません。
  - 最小化・非表示のウインドウには座りません。
  - シェルの`descript.txt`に`seriko.alignmenttodesktop,free`を書く必要はありません。
- 名前を変えたDLL（`osuwari0.dll`など）は互換の対象になりません。本物のDLLが読まれます。

## freeze \[SSP 2.9.53\]

`freeze.dll`の互換です。他のアプリケーションが応答なしになると、`OnApplicationFreeze`イベントが起きます。loadするだけで働き、引数はありません。<br />
Direct SSTPでは、`Module: freeze`を`EXECUTE`で1度呼ぶと働き始め、ゴーストの終了かSHIORIの再読み込みで止まります。

- `OnApplicationFreeze`: 他のアプリケーションが応答なしになった。<br />Reference0: 応答なしになったウインドウのタイトル<br />Reference1: ウインドウのHWND（10進数）<br />Reference2: プロセスID（10進数）

原作との違いは次のとおりです。

- 原作は、loadしたスレッドのウインドウからSSPのウインドウを探すので、SHIORIがSSPのメインスレッドで動いていないとイベントが起きません。内蔵の機能には、この制限はありません。
- 応答なしの判定は、Windowsの判定（約5秒）に従います。原作は約1秒です。
- イベントは、プロセスごとに1回起きます。応答が戻ったあとで再び応答なしになると、また起きます。原作はウインドウごとに1回だけで、2度目はありません。
- トークの再生中などは待ち、終わったときにまだ応答なしならイベントが起きます。
- 原作は`Argument0`に`freeze`を渡すと戻ってきませんが、内蔵の機能は何もせずに200を返します。

## bln（easyballoon） \[SSP 2.9.53\]

easyballoonの`bln.dll`（1.0 fix1）の互換です。ゴーストのバルーンとは別に、画像と文字の小さなバルーンを出します。バルーンの種類は`bln.txt`に書きます。

### 引数

- `Argument0`: `bln.txt`に書いたバルーンの名前。`clear`なら、出ているバルーンを全て消します（`life,orusuban`のものは残ります）。
- `Argument1`: 表示するスクリプト。省略するか空にすると、`Argument0`と`Argument4`が一致するバルーンを消します。`noscript`なら画像だけを出します。
- `Argument2`: (省略可)xのずれ。`offset.x`に足します。
- `Argument3`: (省略可)yのずれ。`offset.y`に足します。
- `Argument4`: (省略可)識別ID。同じ名前のバルーンを同時に複数出すときに付けます。名前とIDが同じバルーンが出ていれば、消して出し直します。
- `Argument5`: (省略可)名前とIDが同じバルーンが出ているときの動作。`1`は出したままスクリプトを差し替え、`2`は出したままスクリプトの末尾に足します。省略時は出し直します。

成功は204、名前が`bln.txt`に無いときと`Argument0`が無いときは400です。同時に出せるのは64個までです。

### スクリプト

50ミリ秒ごとに1文字ずつ表示します。使えるタグは次のものだけで、ほかのタグは文字としてそのまま出ます。

- `\n`: 改行する。
- `\w数字`: 数字×50ミリ秒待つ。数字は1桁（省略時は1）。
- `\_q`: 次の`\_q`まで（無ければ最後まで）を一度に表示する。間では`\n`だけが働き、この一覧のほかのタグは無視する。
- `\b数字`: 数字の文字数だけ、前の文字を消す。数字は1桁（省略時は1）。
- `\c`: 表示した文字を全て消す。
- `\l`: スクリプトの先頭に戻って繰り返す。表示した文字は消えないので、必要なら先頭に`\c`を書く。

### bln.txt

DLLと同じフォルダに置きます。Direct SSTPで呼ぶときは、ゴーストの`master`フォルダに置きます。文字コードはShift_JISかUTF-8です。

`[名前]`の行から次の`[名前]`の行までが、1種類のバルーンの設定です。`キー,値`を1行に1つずつ書きます。行の先頭か空白の後ろの`//`から行末までは、コメントになります。長さの単位は、画像の等倍でのドットです。

| キー | 値 | 省略時 |
|---|---|---|
| `position` | 出す場所（下の表） | `sakura` |
| `skin` | 画像のファイル名。相対パスの基準は`bln.txt`のあるフォルダ | なし（画像が無いと、バルーンは出ない） |
| `skin.left` `skin.right` | キャラクターの左に出るとき・右に出るときの画像。片方だけ書くと、もう片方にも使う。`position`が`sakura` `kero`以外のときは`skin.left`を使う | `skin`の画像 |
| `offset.x` `offset.y` | 位置のずれ。`sakura` `kero`の`offset.x`は、キャラクターから離れる向きが正 | 0 |
| `offset.random` | 位置を不規則にずらす幅。左上の向き（`sakura` `kero`の横方向は、キャラクターに近づく向き）に、最大でこの値だけずれる | 0 |
| `disparea.left` `disparea.top` `disparea.right` `disparea.bottom` | 文字を出す範囲。画像の左上からの座標 | 画像の端 |
| `life` | 文字を出し終わってから消えるまでの時間（ミリ秒）。`auto`は16000、`infinitely`と0は自動では消えない。`orusuban`は下記 | `auto` |
| `nooverlap` | 1なら、ゴーストの次のトークが始まったときに消える | 0 |
| `startdelay` | 画像が出てから文字を出し始めるまでの時間（ミリ秒） | 0 |
| `font.face` | フォント名 | `ＭＳ ゴシック` |
| `font.size` | 文字の大きさ | 12 |
| `font.color` | 文字の色。`#RRGGBB` | `#000000` |
| `font.bold` | 1なら太字 | 0 |
| `clickerase` | 1なら、クリックすると消える | 1 |
| `dragmove.horizontal` `dragmove.vertical` | 1なら、横・縦にドラッグで動かせる。`clickerase`が0のときだけ働く | 0 |
| `slide.vx` `slide.vy` | 50ミリ秒ごとに動く量。`sakura` `kero`の`slide.vx`は、キャラクターから離れる向きが正 | 0 |
| `slide.autostop` | `slide`の動きを止めるまでの時間（ミリ秒）。0は止まらない | 0 |
| `action.method` | 揺れ方。`sinwave`（なめらかな往復）か`vibrate`（不規則な振動） | なし（揺れない） |
| `action.reference0`～`action.reference3` | `action.method`の設定（下の表） | 0 |

`position`の値は次のとおりです。

| 値 | 場所 |
|---|---|
| `sakura` `kero` | `\0` / `\1`のキャラクターの横。キャラクターが画面の右半分にいれば左側、左半分にいれば右側 |
| `sakurab` `kerob` | `\0` / `\1`のバルーンの左上 |
| `lefttop` `centertop` `righttop` | 画面の上端の左・中央・右 |
| `leftcenter` `center` `rightcenter` | 画面の縦中央の左・中央・右 |
| `leftbottom` `centerbottom` `rightbottom` | 画面の下端の左・中央・右 |

`action.reference0`～`action.reference3`の意味は次のとおりです。

| キー | `sinwave` | `vibrate` |
|---|---|---|
| `action.reference0` | 向き。0は横、それ以外は縦 | 横の揺れ幅 |
| `action.reference1` | 揺れ幅 | 縦の揺れ幅 |
| `action.reference2` | 1往復の時間（ミリ秒）。0は揺れない | 揺れる間隔（ミリ秒） |
| `action.reference3` | 揺れる時間（ミリ秒）。0は止まらない | 揺れる時間（ミリ秒）。0は止まらない |

`life,orusuban`は、ゴーストの切り替えの間だけ出すバルーンです。切り替えが始まると出て、終わると消えます。SAORIを呼んでから30秒以内に切り替えが始まらなければ、出ません。`position`に`sakura` `kero` `sakurab` `kerob`は使えません。

```
[news]
position,sakura
skin,news.png
disparea.left,10
disparea.top,8
disparea.right,150
disparea.bottom,60
offset.y,40
font.color,#404040
life,5000 // 5秒で消える
```

### イベント

SAORIを呼んだゴーストに、次のイベントが届きます。`life,orusuban`のバルーンでは起きません。

- `OnEBMouseClick`: バルーンがクリックされた。<br />Reference0: バルーンの名前<br />Reference1: x座標<br />Reference2: y座標<br />Reference3: 識別ID<br />Reference4: 左クリックで0、右クリックで1
- `OnEBMouseDoubleClick`: バルーンがダブルクリックされた。2回目のクリックで、`OnEBMouseClick`の代わりに起きる。<br />Reference0～3: `OnEBMouseClick`と同じ
- `OnEBMouseMove`: バルーンの上でマウスが動いた。約0.5秒に1回まで起きる。<br />Reference0～3: `OnEBMouseClick`と同じ

座標は、画像の左上を原点とする、等倍でのドット数です。

### 原作との違い

- 原作はSSPのウインドウをタイトルで探すので、ウインドウモードや、日本語以外の環境では、キャラクターの横のバルーンが出ません。内蔵の機能では出ます。
- シェル・バルーンの拡大率に合わせて、大きさと位置のずれが変わります。
- 常に最前面ではなく、ゴーストのウインドウのすぐ手前に出ます。
- 半透明の画像は、半透明のまま出ます。不透明な画像は、原作と同じく左上の色が透明になります。
- 原作ではSSPで出なかった`sakurab` `kerob`も出ます。
- `bln.txt`は、バルーンを出すたびに読み直します。原作はload時に1度だけ読みます。

## dsaudio \[SSP 2.9.40\]

miyama氏の`dsaudio.dll`（1.5.1）の互換です。ゴーストの`\![sound]`と同じ再生の仕組みで音を鳴らします。引数は原作と同じ位置引数で、`Argument0`にコマンド名、`Argument1`に値を渡します。

- `hwnd`: 受け付けるだけです。イベントは、そのゴーストへ届きます。
- `load`: `Argument1`のファイルを読み込みます。`Result`は、ファイルがあれば`S_OK`、無ければ`E_FAIL`です（再生できるかどうかまでは確かめません）。`Value0`に曲名、`Value1`にアーティスト名、`Value2`にアルバム名が返ります（ID3・ASF・Vorbis commentなどのタグから読みます。タグが無い項目は空です）。相対パスの基準は、Direct SSTPではゴーストの`master`フォルダです（原作はDLLのある場所です）。鳴っている曲は止まりません。
- `play`: `load`した曲を鳴らします。演奏中の曲への`play`は何もしません。一時停止中の曲への`play`は、一時停止した位置から再開します。`load`していなければ204です。
- `pause`: 読み込んだ曲を、フェードアウトしてから一時停止します。
- `stop`: 読み込んだ曲を、フェードアウトしてから止めて、先頭に戻します。止めたときは`OnDSAPlayFinish`は起きません。
- `loop`: `Argument1`に`enable` / `disable`を指定します（既定は`disable`）。有効にすると、曲の終わりに先頭へ戻って続けます。
- `volume`: `Argument1`に0～10000（既定は10000）を指定します。`Argument1`を省略すると、今の値を`Result`で返します。原作と同じ曲線で音量が決まります（5000でおよそ-29dB）。
- `mvolume`: 原作はWindowsのマスター音量を操作しますが、SSPはOSの設定に触れないので、値を覚えて返すだけです（音量は変わりません）。
- `seek`: `Argument1`に0（先頭）～10000（末尾）を指定して、今の曲の再生位置を動かします。
- `xfade`: 曲を切り替えるときのクロスフェードの速さを、`Argument1`に`slow` / `normal` / `fast`で指定します。指定しないときの速さは、`fast`より少し速い設定です（原作のreadmeは「既定は`normal`」と書いていますが、原作の実際の既定も、下の表の「既定」の行のとおりです）。
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: 歌詞に関するコマンドです。実装していません。204を返します。

### クロスフェード（`xfade`）

クロスフェードは**ループのためのものではありません**。`play`を発行したとき、別の曲が演奏中であれば、鳴っていた曲を消しながら新しい曲を上げます。

| 場面 | 新しい曲 | 鳴っていた曲 |
|---|---|---|
| `play`（別の曲が演奏中） | `xfade`の速さで上げる | `xfade`の速さで下げて、消えたら止める（先頭に戻す） |
| `play`（鳴っている曲が無い。一時停止からの再開も同じ） | 約0.1秒で上げる | - |
| `pause` / `stop` | - | 約0.7秒以内で下げて、消えたら一時停止 / 停止 |
| ループで先頭に戻るとき | 約0.1秒で上げる（クロスフェードはしない） | - |

新しい曲は、音量の半分の位置から上げ始めます。`xfade`で変わる時間は次のとおりです。

| 設定 | 鳴っていた曲が消えるまで | 新しい曲が上がりきるまで |
|---|---|---|
| `slow` | 約13秒 | 約7秒 |
| `normal` | 約5秒 | 約2.5秒 |
| `fast` | 約3秒 | 約1.4秒 |
| 既定 | 約2秒 | 約1秒 |

- 時間は、音量が最大のときの目安です。小さい音量から下げ始めたときは、そのぶん短くなります。
- `xfade`の指定は、次の`play`から効きます。
- `load`は鳴っている曲を止めません。曲の切り替えは`play`で起きます。

### イベント

SAORIを呼んだゴーストに、次のイベントが届きます。

- `OnDSAPlayFinish`: 曲が最後まで演奏された（`loop`が無効のとき）。`stop`で止めたときは起きません。<br />Reference0: `load`で指定したファイル名（指定のまま。相対パスは相対のままです）
- `OnDSAPlayLoop`: ループで曲の先頭に戻った。<br />Reference0: `load`で指定したファイル名

### 原作との違い

- 相対パスの基準が、DLLのある場所ではなく、Direct SSTPではゴーストの`master`フォルダになります。
- 未知のコマンドは、原作が200を返しますが、SSPは400を返します。
- 歌詞に関するコマンドは実装していません。`mvolume`は値を覚えるだけです。
- 曲の識別がファイルのパスなので、鳴っている曲と同じファイルを`load`してから`play`しても、演奏中なら何もしません。
