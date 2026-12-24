# Method: EXECUTE

The EXECUTE method can retrieve various information about a ghost and execute various commands without using Sakura Script.<br />
The ghost does not speak when this method is executed, but its internal state may change.

## EXECUTE example

```
EXECUTE SSTP/1.1
Charset: UTF-8
Sender: SSTPクライアント
Command: GetName
```

## Request-specific headers

- **Command or Command\[param1,param2...\]**: The command to execute. Its behavior and returned information are described below.<br />
  The parameters to pass to the command are specified inside the square brackets.
- **Reference\* \[SSP\]**: Parameters can also be specified in headers starting with Reference0 instead of using square brackets.

See below for the strings that can be specified in the Command header and the results returned as response "additional data".

## Commands available in the Command header and returned additional data

- **GetName**: The running ghost's (`\0` name),(`\1` name), separated by a comma
- **GetNames \[SSP\]**: A list of currently installed `\0` names, separated by newlines and terminated by a blank line.
- **GetFMO \[SSP 2.5.57\] \[remote restrictions apply\]**: Retrieves information equivalent to the contents of [FMO](../fmo-mutex/index.md).<br />
  However, it is limited to information managed within the application communicating via SSTP, unlike the actual FMO shared by concurrently running applications.<br />
  It is primarily used by console applications and others that have no window and cannot send Direct SSTP, to use the ReceiverGhostHWnd header with Socket SSTP alone and achieve functionality equivalent to Direct SSTP.<br />
  Entries are separated by newlines and terminated by a blank line.<br />
  For remote requests, path information is omitted and the header and hwnd are replaced with dummy values.
- **GetGhostName \[SSP\]**: The name of the running ghost itself (name in descript.txt)
- **GetShellName \[SSP\]**: The name of the shell currently used by the running ghost
- **GetBalloonName \[SSP\]**: The name of the balloon currently used by the running ghost
- **GetVersion**: The version of the baseware (the running software)
- **GetGhostNameList \[SSP 2.6.53\]**: A newline-separated list of the names (name in descript.txt) of all ghosts recognized by SSP
- **GetShellNameList \[SSP 2.6.53\]**: A newline-separated list of the names (name in descript.txt) of all shells recognized by the running ghost
- **GetBalloonNameList \[SSP 2.6.53\]**: A newline-separated list of the names (name in descript.txt) of all balloons recognized by SSP
- **GetHeadlineNameList \[SSP 2.6.53\]**: A newline-separated list of the names (name in descript.txt) of all headlines recognized by SSP
- **GetPluginNameList \[SSP 2.6.53\]**: A newline-separated list of the names (name in descript.txt) of all plugins recognized by SSP
- **GetGhostUUIDList \[SSP 2.9.35\]**: A newline-separated list of the [UUID](../../list/propertysystem/property-system/general-property/uuid.md) values of all ghosts recognized by SSP. The order is the same as GetGhostNameList.<br />
  **GetBalloonUUIDList \[SSP 2.9.35\]**: UUID values of all balloons. The order is the same as GetBalloonNameList.<br />
  **GetShellUUIDList \[SSP 2.9.35\]**: UUID values of all shells recognized by the running ghost. The order is the same as GetShellNameList.<br />
  UUID values are calculated from the values in descript.txt using the [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) procedure (the same as `uuid` in the property system).
- **GetGhostMetaInfoList \[SSP 2.9.35\]**: A newline-separated list of metainfo folder URLs for all ghosts recognized by SSP. The order is the same as GetGhostNameList.<br />
  **GetBalloonMetaInfoList \[SSP 2.9.35\]**: metainfo folder URLs for all balloons. The order is the same as GetBalloonNameList.<br />
  **GetShellMetaInfoList \[SSP 2.9.35\]**: metainfo folder URLs for all shells recognized by the running ghost. The order is the same as GetShellNameList.<br />
  These are the [metainfo](../../descript/ghost/descript-txt/metainfo.md) values in descript.txt. If absent, URLs are derived from [githubrepo](../../descript/ghost/descript-txt/githubrepo.md) (assuming the default branch is `master`). Entries with neither are blank lines.
- **GetShortVersion \[SSP 2.6.53\]**: The version of the baseware (the running software), containing only the period-separated version number.<br />
  A simple comparison with ssp.full.version in [version.json](https://ssp.shillest.net/archive/version.json), for example, can check whether it is the latest version.
- **GetStatus \[SSP 2.8.94\]**: The current execution status of the running ghost. The contents are the same as the Status header of a SHIORI/3.0 request and [currentghost.status](../../list/propertysystem/property-system/currentghost.status.md) in the property system.<br />
  Multiple applicable states are separated by commas. See [SHIORI Status header](../../list/propertysystem/property-system/currentghost.status.md) for the meaning of each value.<br />
  If no state applies, there is no additional data (status code 200).<br />
  \[SSP 2.9.39\] GetStatus in EXECUTE also includes `scriptbusy` (a script is waiting to play or is playing). `talking` disappears between queued scripts and between accepting a script and starting playback, but `scriptbusy` remains. A SEND response is returned after the script is queued, so it is always visible if read immediately afterward. It is not added to the Status header of a SHIORI/3.0 request or to `currentghost.status` (to avoid changing ghost-side checks).
- **SetTimeShift \[SSP 2.9.39\] \[not available remotely\]**: Synchronously sets the offset for "virtual modification of the current time" (time machine) without going through the ghost's script. Intended for testing ghosts that depend on the date or time.<br />
  Parameter 0: The offset. Uses the same format as the value of [`\![timemachine,set,値]`](../../list/sakura-script/misc/bang-timemachine-set-value.md) (`+秒` / `-秒` / `0` / an ISO8601 date and time). This sets the offset to the specified value rather than adding it to the current offset.<br />
  Accepted only when SSP is started with `--allow-timemachine-control`. Otherwise, it does nothing, fails with 420, and records a warning in the error log. It cannot be executed remotely (420). If the value is omitted or cannot be parsed, it fails with 400 (the offset remains unchanged).<br />
  On success, the configured offset (in seconds, as a signed integer) is returned as additional data (status code 200). The offset is already applied when the response is received, and the `system.os.timeshift` property also returns that value. The offset lasts only for the current session and is not saved in the settings.
- **Quiet \[not available remotely\]**: Remains silent until Restore is executed or 16 seconds have passed. No additional data (a 200-series status code indicates success).
- **Restore**: Cancels Quiet. No additional data (a 200-series status code indicates success).
- **CompressArchive \[SSP 2.7.23\] \[not available remotely\]**: Compresses the files in the specified folder into a ZIP file. If the destination extension is `.7z`, the archive uses 7z format; otherwise, it uses ZIP format (even if `.lzh` or `.cab` is specified, the contents are ZIP). Hidden files and folders are not included.<br />
  Parameter 0: Archive filename (specify a full path; relative paths are not allowed)<br />
  Parameter 1: Full path to the folder to compress<br />
  Parameter 2 onward: Options (optional)<br />
  The options are as follows.<br />
  --event=event identifier: When an event identifier is specified, compression continues after the response, and an event occurs when it finishes. If the identifier starts with On, an event with that identifier occurs; otherwise, OnCompressArchiveComplete or OnCompressArchiveFailure occurs. If omitted, the response is not returned until processing completes.<br />
  --password=password: Enables AES-encrypted ZIP using the specified password.<br />
  --option=overwrite / --option=append: Controls behavior when the destination file already exists. Same as [`\![execute,compressarchive]`](../../list/sakura-script/misc/bang-execute-compressarchive.md).<br />
  See [OnCompressArchiveComplete](../../list/shiori-event/other/OnCompressArchiveComplete.md) and [OnCompressArchiveFailure](../../list/shiori-event/other/OnCompressArchiveFailure.md) for the events after the operation.<br />
  \[SSP 2.9.25\] From SAORI over DirectSSTP, this can also be called via [CompressArchive in internal_file](../saori-ex/internal_file/internal_file.CompressArchive.md) (relative paths and `/` separators are also supported).<br />
  \[SSP 2.9.33\] If parameter 1 is not a folder (for example, a file path), the command fails with 400 without compressing (if `--event=` is specified, the failure event, OnCompressArchiveFailure or the identifier with `Failure` appended, occurs with `invalid parameter`). Previously, passing a file path caused compression to fail with `file not found`.<br />
  For security reasons, the destination is restricted to locations under folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders).<br />
  This restriction may be tightened as needed, so it is safest to restrict the destination to the folder containing the ghost's own data or its subfolders.<br />
  No additional data (a 200-series status code indicates success).
- **ExtractArchive \[SSP 2.7.23\] \[not available remotely\]**: Extracts the specified archive. In addition to ZIP, it can extract 7z, tar, and other formats (see [ExtractArchive in internal_file](../saori-ex/internal_file/internal_file.ExtractArchive.md#対応する形式) for supported formats).<br />
  Parameter 0: Archive filename (specify a full path; relative paths are not allowed)<br />
  Parameter 1: Full path to the destination folder<br />
  Parameter 2 onward: Options (optional)<br />
  The options are as follows.<br />
  --event=event identifier: When an event identifier is specified, extraction continues after the response, and an event occurs when it finishes. If the identifier starts with On, an event with that identifier occurs; otherwise, OnExtractArchiveComplete or OnExtractArchiveFailure occurs. If omitted, the response is not returned until processing completes.<br />
  --password=password: Extracts using the specified password. \[SSP 2.9.26\] No password input dialog is displayed. If a password is required but missing or incorrect, the operation fails without displaying a dialog (the response is 500; if an event is specified, the event is the identifier plus Failure, or [OnExtractArchiveFailure](../../list/shiori-event/other/OnExtractArchiveFailure.md)). In \[SSP 2.9.25\] and earlier, this option was ignored and a dialog was displayed.<br />
  \[SSP 2.9.26\] If an absolute destination path containing `..` resolves outside folders managed by SSP, it is rejected (previously, extraction outside managed folders was possible).<br />
  See [OnExtractArchiveComplete](../../list/shiori-event/other/OnExtractArchiveComplete.md) and [OnExtractArchiveFailure](../../list/shiori-event/other/OnExtractArchiveFailure.md) for the events after the operation.<br />
  \[SSP 2.9.25\] From SAORI over DirectSSTP, this can also be called via [ExtractArchive in internal_file](../saori-ex/internal_file/internal_file.ExtractArchive.md) (relative paths and `/` separators are also supported).<br />
  For security reasons, extraction is restricted to locations under folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders).<br />
  This restriction may be tightened as needed, so it is safest to restrict the destination to the folder containing the ghost's own data or its subfolders.<br />
  No additional data (a 200-series status code indicates success).
- **DumpSurface \[SSP 2.5.98\] \[not available remotely\]**: Outputs composited surface images to the specified directory. Parameters are the same as [`\![execute,dumpsurface]`](../../list/sakura-script/misc/bang-execute-dumpsurface-ID-prefix-ID-ID.md).<br />
  However, an event ID cannot be specified; specify the directory, scope ID, surface list, prefix, cropping from the zero position, and animation ID \[SSP 2.9.05\] in that order.<br />
  \[SSP 2.9.08\] As with the Sakura Script version, parameters can also be specified in any order using --dir= / --scope= / --surface= / --prefix= / --fromzero= / --animation=, and can be mixed with positional parameters (parameters not starting with -- are assigned in the above order as they appear). All parameters except the directory can be omitted; the scope ID defaults to 0. --event= is ignored.<br />
  Because commas cannot be used in parameters in the DumpSurface\[...\] format, specify surface lists containing commas in Reference0 and subsequent headers.<br />
  Note that the response is not returned until processing finishes.<br />
  No additional data (a 200-series status code indicates success).
- **MoveAsync \[SSP\] \[not available remotely\]**: Performs the same operation as [`\![moveasync]`](../../list/sakura-script/surface/bang-moveasync.note.md) without using Sakura Script. Parameters are specified in the same way as in the Sakura Script version (the completion event specified by `--event=` is delivered to the ghost that owns the character's window).<br />
  A move without async cannot be executed because it cannot return a response before the SSTP timeout and would cause a deadlock.<br />
  No additional data (a 200-series status code indicates success).
- **SetTrayIcon \[SSP\] \[not available remotely\]**: Performs the same operation as [`\![set,tasktrayicon]`](../../list/sakura-script/event/bang-set-tasktrayicon-.ico-duration-eq-runcount-eq.md) without using Sakura Script. Parameters are specified in the same way as in the Sakura Script version.<br />
  No additional data (a 200-series status code indicates success).
- **SetTrayBalloon \[SSP\] \[not available remotely\]**: Performs the same operation as [`\![set,trayballoon]`](../../list/sakura-script/event/bang-set-trayballoon.md) without using Sakura Script. Parameters are specified in the same way as in the Sakura Script version.<br />
  No additional data (a 200-series status code indicates success).
- **SetProperty \[SSP\] \[not available remotely\]**: Writes a value to the [property system](../../list/propertysystem/index.md).<br />
  Parameter 0: Property name<br />
  Parameter 1: Value to set<br />
  No additional data (a 200-series status code indicates success).
- **GetProperty \[SSP\]**: Reads a value from the [property system](../../list/propertysystem/index.md).<br />
  Parameter 0: Property name<br />
  The additional data is the retrieved property value.
- **SetCookie**: Writes to a general-purpose data storage area maintained separately for each client name specified by Sender.<br />
  It is intended to be used like browser cookies.<br />
  Parameter 0: Cookie name<br />
  Parameter 1: Value to set<br />
  No additional data (a 200-series status code indicates success).
- **GetCookie**: Reads from a general-purpose data storage area maintained separately for each client name specified by Sender.<br />
  Parameter 0: Cookie name<br />
  The additional data is the retrieved cookie value.
