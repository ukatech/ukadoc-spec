# `\![execute,compressarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** 未分類コマンド

フォルダをZIPファイルに圧縮する。ファイル名の拡張子が`.7z`のときは7zになる。指定はフルパスで行うことを推奨する。相対パス指定の場合はghost/master/以下の相対パスと解釈される。<br />
オプションは以下の通り。

- **--event=イベント識別子**: イベント識別子を指定すると、Sakura Scriptの続きを実行しながら圧縮を続け、終わり次第イベントが起きる。識別子がOnではじまる場合はその識別子のイベントが発生し、それ以外の場合はOnCompressArchiveCompleteまたはOnCompressArchiveFailureが発生する。省略時は処理が完了するまでスクリプトの実行は停止する。
- **--password=パスワード**: 指定したパスワードを使用してAES暗号化ZIPを有効にする。省略時は暗号化しない。
- **--option=overwrite**: 圧縮先のファイルが既にあれば、消してから作り直す。`--option=overwrite`も`--option=append`も省略したときは、既にあると何も変えずに失敗する。
- **--option=append**: 圧縮先のファイルが既にあれば、その中に追加する。同じ名前のファイルが中にあれば、新しいほうで置き換える（大文字小文字は区別しない）。圧縮先が無ければ新しく作る。ZIPと7z（ファイル名の拡張子が`.7z`のとき）で使える。2.9.52以前では、ZIPに追加すると元の中身が取り出せなくなるので、7zでだけ使う。

動作後のイベントに関する仕様は[OnCompressArchiveComplete](../../shiori-event/other/OnCompressArchiveComplete.md)・[OnCompressArchiveFailure](../../shiori-event/other/OnCompressArchiveFailure.md)を参照。

ディレクトリ名にはフォルダを指定する。\[SSP 2.9.33\] フォルダでない（ファイルのパスなど）ときは、圧縮せずに失敗する（`--event=`を付けていれば、失敗のイベント（OnCompressArchiveFailure、または識別子に`Failure`を付けたもの）の`Reference1`が`invalid parameter`になる）。<br />
セキュリティ上の観点から、圧縮先は、SSP管理下のフォルダ(ghostフォルダ、balloonフォルダなど「フォルダ」設定で指定した場所)以下への展開に制限される。<br />
また、この制限は適宜強化される可能性があるため、ゴースト自身のデータが置かれているフォルダ以下に限定するのが無難。

**対応:** SSP オプション指定は2.7.23以降

## 記述例

```sakurascript
\![execute,compressarchive,backup.zip,savedata,--option=append]ghost/master/savedataフォルダの中身を、ghost/master/backup.zipに追加する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、Emily/Phase4.5のフォルダをtest.zipに圧縮してghostフォルダに置く。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnCompressComplete]非同期で圧縮を実行し、完了時にOnCompressCompleteイベントが発生する。
```
