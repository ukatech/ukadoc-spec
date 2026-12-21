# プロパティシステム

## 概要

プロパティシステムはベースウェアが起動中に保持している各種パラメータに、ゴースト側からアクセスして読み書きする仕組みである。

- [参考:CROW テスト項目資料](http://crow.aqrs.jp/devtest.html)

## プロパティ名の書き方

`currentghost.name`は、現在のゴーストの名前を表す。前半の`currentghost`が対象（現在のゴースト）、後半の`name`が取得する内容（名前）で、`.`でつないで書く。

対象の種類をこのページでは「型」と呼ぶ。同じ型の対象なら、指定する書き方が違っても、後半には同じプロパティ名を使える。例えば`ghostlist(Emily/Phase4.5)`もゴーストを指すので、`ghostlist(Emily/Phase4.5).name`と書ける。

| 型 | 対象を指定する書き方の例 | プロパティ名を付けた例 |
|---|---|---|
| [ゴースト情報](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [シェル情報](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [バルーン情報](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [ヘッドライン情報](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [プラグイン情報](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [モニター情報](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [利用率情報](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |

`index(ID)`や`scope(ID)`のIDと`index(順位)`の順位は0から始まる番号である。`汎用プロパティ名`と書かれている部分には[汎用プロパティ名](general-property/index.md)の一覧にある名前を書く。

### よく使うプロパティ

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

## 記述例

プロパティシステムを利用するには、環境変数と通常のタグの二つの方法がある。<br />
SAKURA Scriptおよび環境変数のプロパティシステムの項もそれぞれ参照のこと。

- **[%property\[プロパティ名\]](../../sakura-script/environment-variable/pct-property.md)**: 環境変数としてプロパティを参照し、値を埋め込む。<br />
  単に値をそのまま表示したい場合に用いる。<br />
  以下はベースウェアの名前とバージョンをその場に埋め込む（表示する）。

  ```
  %property[baseware.name] ver,%property[baseware.version]
  ```

- **[`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md)**: さくらスクリプトのタグによって任意名のSHIORI Eventを発生させ、そのReferenceを通じてプロパティを取得する。<br />
  プロパティをもとにSHIORI側でアクションを起こしたい場合に用いる。<br />
  以下はID「OnGetSakuraName」というSHIORI Eventを発生させ、そのreference0としてゴースト「Emily/Phase4.5」の相方側名（Teddy）を通知させる。

  ```
  \![get,property,OnGetSakuraName,ghostlist(Emily/Phase4.5).keroname]
  ```

- **[`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md)**: さくらスクリプトのタグによってプロパティを書き替える。<br />
  全てのプロパティに対して書き込みが許されているわけではないが、このページの項目で*\[SET有効\]*とあるものはこのようにして操作可能。<br />
  以下はシェル「ULTIMATE FORM」を、オーナードローメニューのシェル切り替えメニューから隠す例。

  ```
  \![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
  ```
