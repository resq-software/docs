# Function: witnessingKeys()

> **witnessingKeys**(`prepare`, `witness`): [`PrepareRequest`](../../redirect/type-aliases/PrepareRequest)

Defined in: [packages/http/src/redirect-policy.ts:318](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L318)

**`Internal`**

Wraps one attempt's prepare step (or none) so that `witness` records whether
every request the attempt sends with a method that is not idempotent carries
a usable `Idempotency-Key`, which lets `future.strictRetry` retry a `POST` or
`PATCH`. It reads each request as it leaves the prepare step: after the
client's own request step (`mapRequest`, which may set, strip or rewrite),
after the origin-scoped headers and the call's key are applied, and on every
hop the fetcher follows itself, so a hop to another origin, which drops the
key, counts against it. A client provided through `asHttpClient` runs its
request step inside its send step, but still before this. What a client does
to a request inside its send step itself (in `transform`, say) is not seen.
Starts the attempt at "nothing prepared" (`undefined`), which a refused
request leaves as it is.

## Parameters

### prepare

[`PrepareRequest`](../../redirect/type-aliases/PrepareRequest) \| `undefined`

### witness

[`KeyWitness`](../../idempotency/interfaces/KeyWitness)

## Returns

[`PrepareRequest`](../../redirect/type-aliases/PrepareRequest)
