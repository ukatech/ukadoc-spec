# system.monitor.index(ID).wallpaper.(キー)

**カテゴリ:** プロパティシステム

**型:** [モニター情報](type/monitor-info.md)（`system.monitor.index(ID)`のみ）

IDのモニターに設定されている、OS側のデスクトップ壁紙。(キー)に入る文字列は以下の通り。IDは[system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md)などと同じモニター番号。

- **path**: 壁紙画像のフルパス。単色背景の場合や取得できなかった場合は空。<br />
  Windowsの仕様上、利用者が選んだ元の画像ファイルではなく、OSが作成したキャッシュ(TranscodedWallpaperやスポットライトのキャッシュ)のパスになることがある。
- **fit**: 表示スタイル。center / tile / stretch / fit / fill / span のいずれか。OSがモニターごとに保持していないため、現状はすべてのモニターで同じ値になる。

[ウインドウモード](../../shiori-event/os-state/OnWindowModeChange.md)でも、ここで読めるのはOS側の壁紙で、コンテナの背景ではない。ゴーストから見た壁紙は[system.wallpaper.(キー)](system.wallpaper.md)で読める。<br />
モニターごとの壁紙を扱えない環境(Windows 7以前)と、IDのモニターが無い場合は、取得に失敗する。<br />
値は[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)のReference6以降と同じ(ウインドウモード中を除く)。

**対応:** SSP 2.9.51
