# Type Alias: RequestBody

> **RequestBody** = [`JsonValue`](./JsonValue) \| `FormData`

Defined in: [packages/http/src/types.ts:1077](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1077)

Represents a type-safe request body for HTTP methods that support a body.

Either a JSON-serialisable value (encoded via `bodyType: "json"`/`"text"`) or
a FormData instance (encoded via `bodyType: "form"`). Bytes, `Blob`s
and `URLSearchParams` are typed separately ([RawBody](./RawBody),
[UrlEncodedBody](./UrlEncodedBody)) and accepted only with the `bodyType` that sends
them, so they can never be JSON-encoded by mistake. A JSON-shaped value
type-checks with any `bodyType`; one that `"form"`, `"raw"` or
`"urlencoded"` cannot send fails before anything is sent.
