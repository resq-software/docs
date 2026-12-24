# Type Alias: ClientRejectionReason

> **ClientRejectionReason** = `Extract`\<[`FetcherErrorReason`](../../errors/type-aliases/FetcherErrorReason), `"circuit-open"` \| `"rate-limited"` \| `"client-error"`\>

Defined in: packages/http/src/client.ts:42

What a client raised instead of sending, as `FetcherError.reason` names it.
