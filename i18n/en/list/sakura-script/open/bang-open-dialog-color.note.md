# Open file / Save file / Select folder / Select color palette parameters

All parameters are optional.

- **--title=text**: The text displayed in the dialog's title bar<br />
  If omitted, the default is "Open File" for the open dialog, "Save File" for the save dialog, blank for the folder dialog, and "Color Settings" for the color dialog.
- **--dir=path**: The initially displayed folder, specified as an absolute path<br />
  If omitted, the folder last opened in the dialog is used.<br />
  The following values can be used as the path to specify special Windows folders:<br />
  \_\_system_mydocument\_\_<br />
  \_\_system_mypictures\_\_<br />
  \_\_system_myvideo\_\_<br />
  \_\_system_mymusic\_\_<br />
  \_\_system_desktop\_\_
- **--filter=filter**: Specify a value such as BMP|\*.bmp|Other|\*.png;\*.gif<br />
  Valid only for open and save dialogs. If omitted, all files (\*.\*) are shown.
- **--ext=extension**: The default extension when saving<br />
  Valid only for save dialogs. If omitted, no extension is added.
- **--name=filename**: The default filename when saving<br />
  Valid only for save dialogs. If omitted, the field is blank.
- **--id=event ID**: The ID sent to OnSystemDialog/OnSystemDialogCancel<br />
  If the event ID starts with On, an event with that ID occurs. The Reference contents are the same as for OnSystemDialog. If omitted, the ID is empty.<br />
  Reference0 contains "open", "save", or "folder", depending on the dialog type.
