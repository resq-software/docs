# Type Alias: UrlEncodedBody

> **UrlEncodedBody** = `URLSearchParams` \| [`QueryParams`](./QueryParams)

Defined in: [packages/http/src/types.ts:1097](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1097)

A body `bodyType: "urlencoded"` sends as `application/x-www-form-urlencoded`:
a `URLSearchParams`, or a flat record encoded like [QueryParams](./QueryParams)
(`null` and `undefined` values left out, an array repeating its key for each
item it holds, other values through `String(...)`). It is read when the call
runs.
