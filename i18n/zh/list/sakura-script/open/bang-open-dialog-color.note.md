# 打开文件 / 保存文件 / 选择文件夹 / 选择调色板参数

所有参数均可省略。

- **--title=文本**: 显示在对话框标题栏中的文本<br />
  省略时，open 对话框为“Open File”，save 对话框为“Save File”，folder 对话框为空，color 对话框为“色の設定”。
- **--dir=路径**: 初始显示的文件夹，以绝对路径指定<br />
  省略时使用上次在对话框中打开的文件夹<br />
  路径部分可使用以下值指定 Windows 的特殊文件夹<br />
  \_\_system_mydocument\_\_<br />
  \_\_system_mypictures\_\_<br />
  \_\_system_myvideo\_\_<br />
  \_\_system_mymusic\_\_<br />
  \_\_system_desktop\_\_
- **--filter=筛选器**: 按 BMP|\*.bmp|其他|\*.png;\*.gif 的形式编写<br />
  仅对 open 对话框和 save 对话框有效。省略时为所有文件（\*.\*）。
- **--ext=扩展名**: 保存时的默认扩展名<br />
  仅对 save 对话框有效。省略时不补充扩展名。
- **--name=文件名**: 保存时的默认文件名<br />
  仅对 save 对话框有效。省略时为空。
- **--id=事件ID**: 发送给 OnSystemDialog/OnSystemDialogCancel 的 ID<br />
  将事件 ID 设为以 On 开头的名称时，触发该 ID 对应的事件。Reference 的内容与 OnSystemDialog 相同。省略时 ID 为空。<br />
  Reference0 根据对话框类型包含“open”“save”“folder”中的一个值。
