---
'@modelcontextprotocol/core-internal': patch
'@modelcontextprotocol/client': patch
---

`Protocol.request()` now surfaces a deliberate `AbortSignal` cancellation distinctly from a real timeout. A real timeout still settles as `SdkError(SdkErrorCode.RequestTimeout)`; an abort settles as the abort `reason` itself when it is already an `Error` (e.g. the `DOMException` produced by `controller.abort()`), otherwise as an `AbortError` `DOMException` — matching the contract documented on `RequestOptions.signal`. Callers can now tell `controller.abort()` apart from a timeout instead of receiving `RequestTimeout` for both. Fixes #2165.
