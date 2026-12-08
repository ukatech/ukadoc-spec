# response

## Sample

```
SHIORI/3.0 200 OK
Charset: UTF-8
Sender: AYA
Value: \1\s[10]\0\s[0]\e
```

Note: Line endings are CR+LF.<br />
Note: The response must end with a blank line ((CR+LF)x2 including the end of the preceding line).

- **Status code**: As in HTTP, 200-series codes indicate success; all others indicate some kind of failure (error).<br />
  The codes currently in primary use are listed below.

  - **200**: 200 OK<br />
    Success, with a return value (Value).
  - **204**: 204 No Content<br />
    Success, with no return value.
  - **311**: 311 Not Enough<br />
    For ID: OnTeach (the SHIORI/2 series TEACH method), indicates that further information is needed.<br />
    Reopen the input box to prompt the user, and add a Reference containing the input string once input is complete.
  - **312**: 312 Advice<br />
    For ID: OnTeach (the SHIORI/2 series TEACH method), indicates that the most recently entered string cannot be interpreted and should be discarded.<br />
    Discard the last Reference, reopen the input box to prompt the user, and add a Reference containing the input string once input is complete.
  - **400**: 400 Bad Request<br />
    The request string could not be interpreted.
  - **500**: 500 Internal Server Error<br />
    An error occurred inside SHIORI, and it could not return a response.

- **Charset**: Character encoding. Preferably on the first line, or at least before any line containing characters outside the ASCII range.

- **Sender**: Sender. Usually the name of the SHIORI.

- **Value**: The script to be spoken.

- **ValueNotify \[SSP extension 2.5.35\]**: *\[Experimental feature\]*<br />
  An extension for executing Sakura Script even when the request method is NOTIFY.<br />
  Sakura Script returned in this header is executed immediately. For GET, it is executed before the script in the Value header.<br />
  The tags that can be executed are extremely limited; all other tags and strings are ignored.<br />
  <del>Ignored when the method is not NOTIFY or when a Value header is already present.</del> This restriction was removed in 2.6.76.<br />
  The tags currently available for execution are:

  - `\![sound]`
  - `\![set,trayicon]`
  - `\![set,trayballoon]`
  - `\![raise]`
  - `\![raiseother]`
  - `\![raiseplugin]`
  - `\![timerraiseother]`
  - `\![timerraiseplugin]`
  - `\![notify]`
  - `\![notifyother]`
  - `\![notifyplugin]`
  - `\![get,property]` ＋2.6.82
  - `\![set,property]` ＋2.6.82
  - `\![gamepad,keyassign]` ＋2.9.45
  - `\![gamepad,keyunassign]` ＋2.9.45
  - `\![gamepad,keyclear]` ＋2.9.45

- **SecurityLevel \[SSP extension\]**: One of the following.

  - **local**: Security level equivalent to a script from within the current machine.
  - **external**: Security level equivalent to a script from outside the current machine.

  The SecurityLevel of the script to be spoken. If external, some scripts cannot be executed due to security features.

- **Marker \[SSP extension\]**: A string to display in the balloon marker (additional information below the balloon).

- **ErrorLevel \[SSP extension\]**: The level of an error that occurred inside SHIORI. One of the following. To represent multiple errors, separate them with byte value 1.

  - **info**: Information. Not an error.
  - **notice**: Notification. For example, a description that should be corrected but is not quite an error.
  - **warning**: Warning. For example, a description error that has not stopped processing but should be addressed.
  - **error**: Normal error. A description error or similar issue has stopped some processing and it cannot resume.
  - **critical**: Critical error. Worse than error and should be addressed immediately.

  If this header is present, the user is notified that an error has occurred.<br />
  The user can configure which levels trigger notifications. Normally, error and above.<br />
  In SSP, the error is recorded in the error log and an error icon appears in the notification area.

- **ErrorDescription \[SSP extension\]**: Details of errors that occurred inside SHIORI. Valid only when ErrorLevel is present.<br />
  To represent multiple errors, separate them with byte value 1.<br />
  ErrorLevel and ErrorDescription must have the same number of elements.

- **BalloonOffset \[SSP extension\]**: Balloon offset values (X,Y).

- **Reference0**: When sending a communicate, the name of the ghost's `\0` side.

- **Reference1～**: Additional information for the communicate.<br />
  Reference1 in the response = Reference0 in SSTP Communicate = Reference2 in the recipient's OnCommunicate<br />
  Note that these indices differ as shown above for compatibility reasons.

- **Age \[SSP extension\]**: The generation count of the communicate. Zero initially. Incremented by +1 with each exchange.<br />
  Although an SSP extension, it is effectively SHIORI/2.x compatibility processing.

- **MarkerSend \[SSP extension\]**: A balloon marker string to display to the other party during a communicate.<br />
  Sent as the SSTP Marker header.

- **X-SSTP-PassThru-(arbitrary string) \[SSP 2.5.03～ extension\]**: Only when responding to an event notification from SSTP, this header is added unchanged to the SSTP response.<br />
  It is ignored otherwise.<br />
  Multiple headers can be specified, but their names must differ if multiple headers are returned.<br />
  (The old header name X-SSTP-Return- is scheduled for removal.)
