# system.wallpaper.(キー)

**カテゴリ:** プロパティシステム

ゴーストから見たデスクトップの壁紙。(キー)に入る文字列は以下の通り。

- **path**: 壁紙画像のフルパス。単色背景の場合や取得できなかった場合は空。<br />
  Windowsの仕様上、利用者が選んだ元の画像ファイルではなく、OSが作成したキャッシュ(TranscodedWallpaperやスポットライトのキャッシュ)のパスになることがある。
- **fit**: 表示スタイル。center / tile / stretch / fit / fill / span のいずれか。<br />
  ウインドウモードでコンテナの背景が画像の場合は stretch-x / stretch-y もあり得る。白・灰・黒の場合は center。
- **color**: デスクトップの背景色。壁紙の余白に出る色。R,G,B の半角カンマ区切り。

[ウインドウモード](../../shiori-event/os-state/OnWindowModeChange.md)では、ゴーストにとっての壁紙はコンテナの背景になる。コンテナの背景が「デスクトップ」ならOS側の壁紙、画像ならその画像、白・灰・黒や画像なしの色指定なら、pathは空でcolorがその色になる。perghost(ゴースト1体につき1枚のコンテナ)の場合は、読み出したゴーストが載っているコンテナの背景になる。<br />
値は[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)のReference2・4・5と同じ。壁紙が変更された際には、このイベントが発生する。<br />
モニタごとのOS側の壁紙は[system.monitor.index(ID).wallpaper.(キー)](system.monitor.index-ID-.wallpaper.md)で読める。

**対応:** SSP 2.9.51
