# `\![execute,dropdefault,file,ファイルパス,ファイルパス...]` `\![execute,dropdefault,url,URL,種別]`

**カテゴリ:** Uncategorized command

Performs the baseware's default handling that was skipped because the ghost responded to a drag-and-drop event.<br />
Use this when the ghost should speak in response to a drop and then leave the remaining handling to the baseware. It can be executed later, such as after a selection is made, as well as in the script that responded to the event.

- **file**: Performs the same handling as when there is no response to [OnFileDrop2](../../shiori-event/file-drop/OnFileDrop2.md) (including OnFileDropEx and OnFileDrop). Images open in the image viewer, audio and video in the media player, and archives in the archive viewer. Files that cannot be opened by any of these are ignored (they are not opened in their associated applications).<br />
  For the file paths, pass OnFileDrop2's Reference0 (delimited by byte value 1) as is, or list multiple paths separated by commas. Enclose paths containing commas in " ". Relative paths are based on the ghost's folder (ghost/master).<br />
  There is no default handling for directories when the ghost does not respond, so nothing happens if the first path is a directory.<br />
  Installation of nar and SSF and wallpaper changes ([OnWallpaperChange](../../shiori-event/file-drop/OnWallpaperChange.md)) are handled before OnFileDrop2, so this tag does not perform them.
- **url**: Performs the same handling as when there is no response to [OnURLQuery](../../shiori-event/url-drop/OnURLQuery.md). Pass OnURLQuery's Reference3 as the type, as is.<br />
  Nothing happens if the type is unknown. If the type is omitted, it is determined again from the Content-Type and file contents (requiring another network request).<br />
  This performs the same handling as [`\![execute,install,url]`](bang-execute-install-url-URL.md), but the scope number of subsequent events such as OnURLDropping is the scope that executed this tag.

[OnPictureViewerOpen](../../shiori-event/file-drop/OnPictureViewerOpen.md), [OnMediaPlayerOpen](../../shiori-event/file-drop/OnMediaPlayerOpen.md), and [OnArchiveViewerOpen](../../shiori-event/file-drop/OnArchiveViewerOpen.md) also occur for viewers opened by this tag. Reference1 (the scope number) is the scope that executed this tag.

**対応:** SSP 2.9.10

## 記述例

```sakurascript
\0画像を見せてくれるの？\![execute,dropdefault,file,"C:/Users/user/Pictures/photo.png"]OnFileDrop2に応答して喋ったうえで、ドロップされた画像を画像ビューアーで開く。実際にはOnFileDrop2のReference0をそのまま渡す。
```

```sakurascript
\0ダウンロードするね。\![execute,dropdefault,url,http://ssp.shillest.net/ghost/emily4.nar,nar]OnURLQueryに応答して喋ったうえで、本来の処理(この場合はnarのダウンロードとインストール)を続ける。実際にはOnURLQueryのReference0とReference3をそのまま渡す。
```
