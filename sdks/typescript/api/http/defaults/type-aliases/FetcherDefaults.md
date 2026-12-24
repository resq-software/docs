# Type Alias: FetcherDefaults

> **FetcherDefaults** = `Omit`\<[`FetcherOptions`](../../types/interfaces/FetcherOptions), `PerCallOption` \| `"idempotencyKey"`\> & `object`

Defined in: packages/http/src/defaults.ts:71

What `makeFetcher` takes: every option of [FetcherOptions](../../types/interfaces/FetcherOptions) except
`schema`, `responseType` and `bodyType`, which type one call's result or body,
and with `idempotencyKey` limited to `true`, a new key for every call. A fixed
key would be shared by every call, and a server would answer them all with the
first one's response.

## Type Declaration

### idempotencyKey?

> `optional` **idempotencyKey?**: `true`
