# プロパティシステム

## 概要

プロパティシステムは、ベースウェアが起動中に保持している各種パラメータに、ゴースト側からアクセスして読み書きする仕組みである。ゴーストの名前、表示中のサーフェスのID、OSの情報などを、`currentghost.name`のような「プロパティ名」で指定する。

![ゴーストが、ベースウェアの持っている情報を読み書きする。どの情報かはプロパティ名で指定する](../../../assets/image/property-overview.svg)

プロパティ名の書き方は、プログラミング言語Delphiのプロパティ風になっている。Delphiで`Screen.Monitors[0].Width`のように`.`でつないで値を指定するのと同じように、`system.monitor.index(0).rect`と書く。Delphiを知らなくても、以下の説明だけで使える。

- [参考:CROW テスト項目資料](http://crow.aqrs.jp/devtest.html)

## 使い方

したいことに応じて、次の3つの方法を使い分ける。

| したいこと | 書き方 |
|---|---|
| 値をそのまま表示する | [%property\[プロパティ名\]](../../sakura-script/environment-variable/pct-property.md) |
| 値をSHIORIで受け取り、判定や計算に使う | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| 値を書き換える | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

以下の例では、現在のゴーストを「Emily/Phase4.5」（本体側の名前はEmily、相方側の名前はTeddy）とする。

### 値を表示する

スクリプトの中に`%property[プロパティ名]`と書くと、その部分が値に置き換わる。

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![%property\[currentghost.sakuraname\]と書いた部分がEmilyに置き換わり、「私はEmilyです。」と表示される](../../../assets/image/property-embed.svg)

### 値をSHIORIで受け取る

`\![get,property,イベント名,プロパティ名]`を実行すると、指定した名前のSHIORI Eventが発生し、そのReference0に値が入る。イベント名は自由に決めてよい。

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![スクリプトの実行、値の取得、OnGetKeroNameイベントの発生、応答のスクリプトという順に進む](../../../assets/image/property-get.svg)

この例では、`OnGetKeroName`のReference0が`Teddy`になる。SHIORI側に`OnGetKeroName`の処理を書いておき、受け取った値を使ったスクリプトを返す。<br />
プロパティ名を`,`で区切って複数並べると、値はReference0、Reference1、…の順に入る。

### 値を書き換える

`\![set,property,プロパティ名,値]`で値を書き換える。書き換えられるのは、説明に*\[SET有効\]*とあるプロパティだけである。

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![実行前はシェルのメニューにmasterとULTIMATE FORMが並び、実行後はULTIMATE FORMが表示されない](../../../assets/image/property-set.svg)

この例では、シェル「ULTIMATE FORM」を、オーナードローメニューのシェル切り替えメニューから隠す。

## よく使うプロパティ

| 取得したいもの | プロパティ名 |
|---|---|
| 現在のゴーストの名前 | `currentghost.name` |
| 現在のゴーストの本体側の名前 | `currentghost.sakuraname` |
| 現在のゴーストの相方側の名前 | `currentghost.keroname` |
| 現在のシェルの名前 | `currentghost.shelllist.current.name` |
| 現在のバルーンの名前 | `currentghost.balloon.name` |
| 本体側に表示しているサーフェスのID | `currentghost.scope(0).surface.num` |
| 現在のゴーストの状態（SHIORI Statusヘッダ） | `currentghost.status` |
| インストールされているゴーストの数 | `ghostlist.count` |
| ベースウェアのバージョン | `baseware.version` |

## プロパティ名の書き方

### 対象と内容をつなぐ

前半に対象（どれの）、後半に取得する内容（何を）を書き、`.`でつなぐ。

![currentghost.nameは現在のゴーストの名前、ghostlist(Emily/Phase4.5).nameはEmily/Phase4.5の名前を表す](../../../assets/image/property-name.svg)

`currentghost.汎用プロパティ名`のように書かれている項目の`汎用プロパティ名`は、そのまま書くのではなく、[汎用プロパティ名](general-property/index.md)の一覧にある名前に置き換える。

### 長い名前は左から読む

`.`が増えても読み方は同じで、左から順に対象を絞り込んでいく。

![currentghost.scope(0).surface.numは、現在のゴーストの、本体側の、サーフェスの、IDと読む](../../../assets/image/property-path.svg)

`scope(ID)`のIDはキャラクターの番号で、0が本体側、1が相方側、2以降がそれ以外のキャラクターを指す。画面に表示されているものとは、次のように対応する。

![画面上の本体側・バルーン・モニターと、それぞれの情報を読むプロパティ名の対応](../../../assets/image/property-screen.svg)

### 一覧の中から選ぶ

ゴーストやバルーンなどの一覧からは、名前か番号で1つを選ぶ。`ghostlist(名前)`のように括弧を直接続けると名前で、`ghostlist.index(番号)`と書くと番号で選べる。番号は0から始まる。

![ghostlist、activeghostlist、history.ghostの3つの一覧。同じゴーストでも、一覧によって番号が違う](../../../assets/image/property-list.svg)

図のゴーストの並びは一例である。件数は`ghostlist.count`のように`count`で取得する。

### 型

「型」は、対象の種類のことである。ゴースト、シェル、バルーン、モニターなどがあり、プロパティ名の後半に何を書けるかは、この種類で決まる。

記入欄の決まった用紙を思い浮かべるとよい。ゴースト用の用紙には「相方側の名前」の欄があるが、バルーン用の用紙にはない。欄の名前がプロパティ名に、用紙の種類が型に当たる。用紙にない欄の値は取得できない。

![ゴースト情報にはkeronameの欄があるが、バルーン情報にはない。モニター情報にはnameの欄もない](../../../assets/image/property-type-card.svg)

図の欄は一部である。全部の欄は、下の表から型ごとのページを開くと分かる。

#### 書き方が違っても、同じ種類なら同じ

現在のゴーストを`currentghost`と書いても、名前で選んで`ghostlist(Emily/Phase4.5)`と書いても、指しているのはどちらもゴーストである。型が同じなので、後ろに付けられるプロパティ名も同じになる。

![currentghost、ghostlist(Emily/Phase4.5)、activeghostlist.index(0)はどれもゴースト情報で、name、craftmanw、sakuraname、keronameを付けられる](../../../assets/image/property-type-same.svg)

ただし、表示中のサーフェスのIDのように、起動中のゴーストでなければ取得できないものもある。[ゴースト情報](type/ghost-info.md)のページでは、この2つを分けて載せている。

#### 途中で種類が変わることがある

`currentghost`はゴーストだが、`currentghost.balloon`は「現在のゴーストが使っているバルーン」なので、型はバルーン情報になる。`currentghost`で始まっていても、型がゴースト情報とは限らない。左から読んで、最後に何を指しているかで見分ける。

![currentghostはゴースト情報、currentghost.balloonはバルーン情報、currentghost.shelllist.currentはシェル情報、currentghost.scope(0).currentmonitorはモニター情報になる](../../../assets/image/property-type-change.svg)

#### 型からプロパティ名を探す

知りたいことが決まっていれば、次の順でプロパティ名を組み立てられる。

![バルーン情報のページから、対象のcurrentghost.balloonと、プロパティ名のcraftmanwを選び、currentghost.balloon.craftmanwとつなぐ](../../../assets/image/property-type-find.svg)

型は次の7つである。`system.year`や`baseware.version`のように、型を考えずに、そのまま書けばよいプロパティもある。

| 型 | 対象を指定する書き方の例 | プロパティ名を付けた例 |
|---|---|---|
| [ゴースト情報](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [シェル情報](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [バルーン情報](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [ヘッドライン情報](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [プラグイン情報](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [モニター情報](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [利用率情報](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
