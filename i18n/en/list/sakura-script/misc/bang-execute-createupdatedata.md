# `\![execute,createupdatedata,出力先ファイル]`

**カテゴリ:** Uncategorized command

Creates update definition files (updates2.dau/updates.txt) for the ghost that executed the script.<br />
Output file: If omitted, the files are created in the ghost's root and ghost/master. Specify an absolute path or a path relative to the ghost's ghost/master folder. \[2.8.98\]<br />
If specified, only one file is created at that path, overwriting any existing file with the same name. If the file name ends in .dau, it is output in the same format as updates2.dau; otherwise, it uses the updates.txt format.<br />
In this case, updates2.dau/updates.txt in the normal output locations (the ghost's root and ghost/master) are neither created nor deleted. If the output location is inside the ghost's folder, the output file itself is not included in the update definition.

**対応:** SSP 2.5.08
