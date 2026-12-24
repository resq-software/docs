# Type Alias: FetcherErrorReason

> **FetcherErrorReason** = `"invalid-option"` \| `"invalid-url"` \| `"invalid-base-url"` \| `"host-blocked"` \| `"host-not-allowed"` \| `"scheme-not-allowed"` \| `"body-encoding"` \| `"body-type-mismatch"` \| `"body-not-allowed"` \| `"redirect-refused"` \| `"redirect-unfollowable"` \| `"redirect-invalid-location"` \| `"redirect-limit"` \| `"network"` \| `"body-read"` \| `"client-error"` \| `"circuit-open"` \| `"rate-limited"` \| `"concurrency-limited"`

Defined in: [packages/http/src/errors.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L117)

Why a `rejected` or `transport` failure happened. More reasons may be added in
minor releases, so treat an unknown one like its kind.

Rejected before a send:
- `invalid-option`: a numeric option, `retryJitter`, a retry hook (and
  `onError` or `retryOn` under `future.terminalOnError`), `idempotencyKey`,
  an `originHeaders` key, `redactedQueryParams`, the `signal`, `bodyType`,
  `validation`, `tracing` or `future` is invalid; or `request()` was given something other than an
  options object, a `method` the package does not send or `params` that are
  not an object, or a `body` it cannot read.
- `invalid-url`, `invalid-base-url`: the URL (`request()`'s `url` included)
  or `baseUrl` cannot be used.
- `host-blocked`, `host-not-allowed`: the host lists refused the target.
- `scheme-not-allowed`: the target is not http(s) where that matters.
- `body-encoding`: the body has no JSON form (a cycle, a `BigInt`), or its
  bytes or fields cannot be read (a detached buffer, a getter that throws).
- `body-type-mismatch`: the body is not one `bodyType` sends (`"form"`
  without a `FormData`; `"raw"` or `"urlencoded"` with anything else; under
  4.0's body rules, `null` for those three, or a function, a symbol or an
  object that is not a plain object, an array or a `FormData` for `"json"`
  and `"text"`).
- `body-not-allowed`: under 4.0's body rules, a `GET` or `HEAD` call was
  given a body.

4.0's body rules apply under `future.strictBody`, and always to a body
`request()` sends or `del()` and `options()` take as `options.body`.

Rejected at a redirect:
- `redirect-refused`: the hop's scheme or host was refused.
- `redirect-unfollowable`: the runtime hid the target, or origin-scoped
  headers are set where redirects cannot be checked.
- `redirect-invalid-location`: the `Location` header cannot be resolved.
- `redirect-limit`: `maxRedirects` was reached.

Transport, or rejected by the client under `future.strictRetry` (all but
`network` and `body-read`, which stay transport failures):
- `network`: the HttpClient's transport failed (Effect's `TransportError`,
  which does not say whether DNS, the connection or TLS failed).
- `body-read`: a 2xx body could not be read.
- `client-error`: the HttpClient failed with anything else, such as the
  error of a client built with a circuit breaker or a rate limiter that is not
  provided through `asHttpClient`, or a combinator's store failure. Retried
  like any transport failure unless `retryOn` refuses it; final under
  `future.strictRetry`.
- `circuit-open`: a client provided through `asHttpClient` or
  `provideHttpClient` refused to send because its circuit breaker is open, or
  half open with its probe in flight. Retried like any transport failure
  unless `retryOn` refuses it, which against an open circuit only waits;
  final under `future.strictRetry`.
- `rate-limited`: such a client refused to send because its rate limiter's
  limit was exceeded (a limiter consumed with `onExceeded: "fail"`; Effect's
  `withRateLimiter` waits instead). Retried the same way, and final under
  `future.strictRetry`.

Rejected while waiting to send:
- `concurrency-limited`: the call's `originLimit` already had `concurrency`
  attempts in flight and `maxQueue` calls waiting for its origin. Nothing was
  sent for that attempt; never retried.
