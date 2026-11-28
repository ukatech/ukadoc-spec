# SAORI over DirectSSTP

## Sending requests

As with [Direct SSTP](../sstp/direct.md), use `WM_COPYDATA` (`dwData = 9801`), put a SAORI/1.0 request in `lpData` instead of an SSTP request, and send it to your ghost's window (the `hwnd` in [FMO](../fmo-mutex/index.md)).<br />
Windows and `WM_COPYDATA` are handled as in Direct SSTP, including sending with SendMessage and setting `cbData`.

```
EXECUTE SAORI/1.0
Module: internal_crypto
Charset: UTF-8
Sender: YAYA
SecurityLevel: Local
HWnd: 1234
Argument0: Digest
Argument1: sha256
Argument2: abc
```

- **Module**: Required. The name of the module to call. Write the DLL name without `.dll` (e.g., `internal_crypto`, `string`). Case-insensitive.<br />
  If missing, returns 400 (`ErrorDescription: invalid parameter`); if the module is unknown, returns 400 (`ErrorDescription: unknown module`).
- **HWnd**: The window that receives the response. If omitted, the window in `wParam` of `WM_COPYDATA` is used (the same rule as SSTP over Direct SSTP).
- **Charset**: The character encoding of the request. The response uses the same encoding.
- **SecurityLevel**: For Direct SSTP, this is always treated as `Local` (the header value is ignored).
- **Sender**: The caller's name. The baseware does not use it.
- **Argument\[n\]**: Arguments. These are the same as in SAORI/1.0.

## Receiving responses

The response is sent to the `HWnd` (or `wParam`) window via `WM_COPYDATA` (`dwData = 9801`). It contains a SAORI/1.0 response beginning with `SAORI/`.<br />
The baseware sends the response while processing the request, so it arrives before the sender's SendMessage call returns.

## Accepted transports

SAORI over DirectSSTP is accepted only through Direct SSTP.<br />
Sending a SAORI/1.0 request via socket SSTP or SSTP over HTTP returns `SAORI/1.0 400 Bad Request` and `ErrorDescription: direct sstp only` (with SSTP over HTTP, this response is returned as the body of an HTTP 200 response).<br />
SAORI requests are not recorded in the SSTP log.

## Calling ghost

When a request is sent to a ghost's window, that ghost is the caller.<br />
If the calling ghost cannot be determined, such as when the request is sent to the baseware's main window, the request is treated as having no ghost (unlike SSTP over Direct SSTP, a displayed ghost is not substituted). Operations that do not use a ghost work normally, while operations that depend on a ghost ([asynchronous calls](async.md) that deliver results via events, relative paths based on the ghost's folder, and so on) return 400 (`ErrorDescription: ghost required`).<br />
The `ReceiverGhostName` / `ReceiverGhostHWnd` / `ReceiverGhostUUID` headers are ignored.

## Preventing response confusion

The baseware treats incoming messages beginning with `SAORI/` (or `SSTP/`) as responses, not requests.

## Feature detection

To check whether a module is available, send `GET Version SAORI/1.0` with a `Module` header. If available, it returns `SAORI/1.0 200 OK` (`Result: SSP Internal` in SSP).<br />
SSP versions that do not support this extension (2.9.12 and earlier) read SAORI/1.0 requests as SSTP requests and return SSTP errors (`SSTP/1.0 501 Not Implemented` for `GET Version`, and `SSTP/1.0 400 Bad Request` for `EXECUTE`).<br />
The sender should determine that the module is unavailable if the response does not begin with `SAORI/1.0 200` or if no response arrives.<br />
A list of SSP's built-in modules and their functions can be obtained with [internal_system](internal_system/index.md) (\[SSP 2.9.40\] names of [compatibility modules](compat.md) can also be obtained). The options and algorithm names accepted by functions, including those added in newer versions of SSP, can be checked with [Describe](internal_system/internal_system.Describe.md).

## ErrorDescription

On failure, the response includes an `ErrorDescription` header with the reason for failure as a fixed English string. This header is not in the original SAORI/1.0 specification and is modeled on the header of the same name in SHIORI/3.0.<br />
The following are used by all modules. For others, see each module's documentation.

- **direct sstp only**: 400. Sent through a transport other than Direct SSTP.
- **unknown module**: 400. The module specified by `Module` does not exist.
- **unknown function**: 400. The function name (`Argument0`) does not exist in the module.
- **ghost required**: 400. An operation that depends on a ghost was requested, but the calling ghost could not be determined.
- **invalid parameter**: 400. A missing `Module` or a missing or invalid argument.

Compatibility modules (compatible with DLL-based SAORI modules) may return 400 without `ErrorDescription`, as in the originals.

## Values that cannot be written in headers

SAORI header values cannot contain line breaks or leading or trailing whitespace (commas are allowed). To pass such data to built-in modules, use a [format](internal.md#バイト列の入力の形式) such as `--data-in=base64`.
