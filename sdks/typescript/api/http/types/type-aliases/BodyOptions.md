# Type Alias: BodyOptions

> **BodyOptions** = \{ `body?`: [`RequestBody`](./RequestBody); `bodyType?`: `"json"` \| `"text"` \| `"form"`; \} \| \{ `body?`: [`RawBody`](./RawBody); `bodyType`: `"raw"`; \} \| \{ `body?`: [`UrlEncodedBody`](./UrlEncodedBody); `bodyType`: `"urlencoded"`; \}

Defined in: [packages/http/src/types.ts:1109](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1109)

A body given in the options, as `request()` takes it and `del()` and
`options()` take it as `options.body`, tied to the `bodyType` that sends it:
a [RequestBody](./RequestBody) for `"json"` (the default), `"text"` and `"form"`, a
[RawBody](./RawBody) for `"raw"` and an [UrlEncodedBody](./UrlEncodedBody) for `"urlencoded"`.

A body given this way is sent under 4.0's rules, whatever `future.strictBody`
says (see [FutureOptions.strictBody](../interfaces/FutureOptions#strictbody)): only `undefined` means "no body",
`null` is sent as the JSON document `null`, and `"json"` and `"text"` refuse a
body they would not send as written.
