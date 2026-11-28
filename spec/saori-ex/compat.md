# 互換モジュール

SSPはよく使われていた次のSAORI DLLの互換の機能を内蔵しています。ゴーストがこれらのDLLをloadすると、SSPはDLLを読まずに内蔵の機能に差し替えます（ファイル名で判定します）。<br />
\[SSP 2.9.13\] これらはDirect SSTPからも、DLL名から`.dll`を除いた名前（`Module: string`など）で呼べます。引数と戻り値は原作のSAORIのままです。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari`（`osuwari`は \[SSP 2.9.33\]）

\[SSP 2.9.40\] 互換モジュールの名前は、[internal_system](internal_system/index.md)の[ListModulesCompat](internal_system/internal_system.ListModulesCompat.md)で、命令名は[ListFunctions](internal_system/internal_system.ListFunctions.md)で、Direct SSTPから調べられます。

\[SSP 2.9.40\] `dsaudio`は、これらと違ってDLLのloadを内蔵の機能に差し替えません。Direct SSTPから`Module: dsaudio`で呼ぶときだけ使えます（ゴーストが`dsaudio.dll`を持っていれば、本物のDLLが読まれます）。

- Direct SSTPには`load` / `unload`が無いので、ゴーストごとに状態を持つもの（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio`）は、そのゴーストの最初の呼び出しで用意し、ゴーストの終了（SHIORIの再読み込みを含む）で捨てます。DLLとしてloadしたものとは状態を共有しません。
- ゴーストなしの呼び出しでは、ゴーストに依存する処理（`httpc`の取得・保存と`bg`、`hanayu`の`show`、`mciaudio`の`load` / `play` / `loop` / `stop`、`dsaudio`の`load` / `play`）は400（`ghost required`）になります。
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
