# Function: makeFetcher()

> **makeFetcher**(`defaults?`): [`Fetcher`](../interfaces/Fetcher)

Defined in: [packages/http/src/make-fetcher.ts:116](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L116)

Makes a client: the verbs with `defaults` merged into every call's options,
before pre-flight. The merge is per option, and a call cannot take away a
default's protection:

- `blockedHosts` and `redactedQueryParams` combine, and when both set
  `allowedHosts`, a host must be on both lists. An empty list, or one that is
  not a list, does not lift the defaults' checks, on the first request or on
  any redirect hop.
- `headers` merge with names compared ignoring case, and `originHeaders` per
  origin; the call wins a clash.
- `onAttemptError` and `onRetry` compose: the default's runs first, then the
  call's, and a failure of one does not stop the other. `onError` composes
  too when either side sets `future.terminalOnError`, under which it follows
  the hook rules; otherwise the call's replaces the default's.
- `future` merges per flag: a call can turn a flag on, not off.
- `signal`s combine, so either one aborts the call.
- `idempotencyKey: true` makes a new key for every call; a key is never shared.
- Every other option, `retryOn` included, is replaced by the call's.

`schema`, `responseType` and `bodyType` type one call's result or body, and
`url`, `method`, `params` and `body` are one call's request, so they are set on
the call, not here. The defaults are checked and copied when
the client is made: changing the object afterwards changes nothing.

Headers in `headers` go to every host a call reaches. Put credentials in
`originHeaders`, keyed by the origin that should see them.

## Parameters

### defaults?

[`FetcherDefaults`](../../defaults/type-aliases/FetcherDefaults)

## Returns

[`Fetcher`](../interfaces/Fetcher)

## Example

```ts
const api = makeFetcher({
  baseUrl: "https://api.example.com",
  allowedHosts: ["api.example.com"],
  originHeaders: { "https://api.example.com": { authorization: `Bearer ${token}` } },
  retries: 2,
});

const users = yield* api.get<User[]>("/users");
```

## Throws

TypeError - When `defaults` is not an options object, holds an option
  a client cannot default or that does not exist, or an invalid value. The
  message names the option and never quotes a header value.
