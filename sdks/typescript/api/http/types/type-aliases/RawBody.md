# Type Alias: RawBody

> **RawBody** = `string` \| `ArrayBuffer` \| `ArrayBufferView` \| `Blob`

Defined in: [packages/http/src/types.ts:1089](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1089)

A body `bodyType: "raw"` sends as it is: a string (`text/plain`), an
`ArrayBuffer`, typed array or `DataView` (`application/octet-stream`, only the
bytes the view covers), or a `Blob` or `File` (its own type, or
`application/octet-stream`). Each can be sent again on a retry, unlike a
stream.

Bytes are copied when the call runs, so changing the buffer afterwards does
not change what a later attempt sends. A `Blob` is handed to the HTTP client
as it is: fetch-based clients (`FetchHttpClient`, `BunHttpClient`) stream it.
