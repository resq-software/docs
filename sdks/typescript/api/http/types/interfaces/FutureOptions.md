# Interface: FutureOptions

Defined in: [packages/http/src/types.ts:243](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L243)

Opt-ins to behaviour that becomes the default in 4.0; see
[FetcherOptions.future](./FetcherOptions#future). Each flag is `false` by default, which keeps
today's behaviour. The option is removed in 4.0, which behaves as if every
flag were on.

## Properties

### bodyFreeMessages?

> `readonly` `optional` **bodyFreeMessages?**: `boolean`

Defined in: [packages/http/src/types.ts:355](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L355)

Applies 4.0's error text: the `message`, `String(error)`, stack,
`Cause.pretty` and `JSON.stringify` of every error the call produces hold
no upstream body text.

The message of a non-2xx response names only its status (`HTTP 503`, a
`429` included), and that of a `2xx` body that is not JSON only its status
and content type (`Response is not valid JSON (status 200, content-type
text/html)`), instead of quoting the body. Every error's message is then
the one its `toSafeJSON()` reports, so `String(error)`, the stack and
`Cause.pretty` hold no body text either.

Every error the call produces, the call's own failure and every error
handed to a hook, also serialises as its `toSafeJSON()`: `JSON.stringify`
then leaves out `responseData`, `bodyExcerpt`, a validation error's
`problems` and anything else `toSafeJSON()` does. The `toJSON` that does
this is an own property that is not enumerable, so `Object.keys` and
spreads do not see it, and it is not part of the class's type.

The body stays on the fields callers read on purpose: `responseData` (the
parsed body, or the decoded value a schema rejected), `bodyExcerpt`, and a
validation error's `problems` (Effect's text, which can quote values).
Anything that lists an error's fields rather than calling `toJSON`, such as
Node's `util.inspect` (which `console` printing uses), still shows them: log
`JSON.stringify(error)` or `toSafeJSON()`.

A `FetcherError` a custom client raises (from a nested call made without
the flag, say) is handed on as a body-free copy built the same way, a
`FetcherError` in its `cause` chain included, rather than as the client's
own object, which is left as it was. Any other `cause` such an error
carries is kept as it is. Errors built outside the fetcher are never
changed.

***

### boundedDefaults?

> `readonly` `optional` **boundedDefaults?**: `boolean`

Defined in: [packages/http/src/types.ts:405](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L405)

Applies 4.0's defaults, so a call is bounded unless a bound is lifted on
purpose. Each applies only to an option left unset; any value set,
`Infinity` included, is used as it is.

- `maxResponseBytes` defaults to 10 MiB (10 485 760 bytes), so a larger
  `2xx` body fails as `too-large`. Raise it, or set `Infinity`, to read
  larger bodies.
- `maxErrorBodyBytes` defaults to 64 KiB (65 536 bytes). It only cuts the
  error body short: a longer one keeps its `bodyExcerpt` but has no
  parsed `responseData`.
- `retryJitter` defaults to `"full"` and `maxRetryDelay` to 30 seconds.
  Both apply to the computed backoff only; a server's `Retry-After` is
  still honoured up to `maxRetryAfter`.
- `retries: Infinity` without a finite `deadline` fails pre-flight with
  `invalid-option`; `deadline: Infinity` does not count.

***

### checkedRedirects?

> `readonly` `optional` **checkedRedirects?**: `boolean`

Defined in: [packages/http/src/types.ts:441](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L441)

Applies 4.0's redirect handling. Outside browser pages and workers (where
neither `window` nor `location` exists) the fetcher follows every redirect
itself, as it already does when host lists, origin-scoped headers or an
idempotency key are set:

- `maxRedirects` applies to every call, and one redirect more fails the call
  as a final `redirect-limit` failure (`rejected`, never retried, `retryOn`
  not asked) instead of the transport's own error, which was retried.
- A client that never followed redirects (a Node `http` client, a test mock)
  now follows them. `maxRedirects: 0` keeps redirects for handling by hand.
- A `redirect-limit` failure carries [FetcherError.location](../../errors/classes/FetcherError#location): where the
  redirect it did not follow pointed, redacted like the request URL. A
  redirect whose target a hop could not go to (another scheme, a host the
  host lists refuse) fails as `redirect-refused` instead, without one.
- A hop to a scheme other than `http` or `https` fails as `redirect-refused`
  before it is sent.
- A `FetchHttpClient.RequestInit` with `redirect: "error"` or `"manual"`
  keeps its meaning on every call: the request is left to the transport,
  and no hop is followed (the first request is still checked and
  prepared). `"manual"` ends as a `status` failure for the 3xx; `"error"`
  as the transport's failure, which is retried. This holds with host lists,
  origin-scoped headers or an idempotency key too, where without the flag
  the fetcher replaces that `redirect` and follows.
- A client that fails on non-2xx responses (`HttpClient.filterStatusOk`)
  now fails on every redirect, which reaches it before the fetcher can
  follow it.
- A cross-origin hop drops `Authorization`, `Proxy-Authorization`, `Cookie`
  and `baggage`, as Effect's redirect follower does; other headers go to
  every hop. A `fetch` that follows drops only `Authorization`.
- Effect opens one client span per hop.

In a page the browser's own following is kept: a manual redirect is opaque
there, and the browser sets the limit.

***

### strictBody?

> `readonly` `optional` **strictBody?**: `boolean`

Defined in: [packages/http/src/types.ts:387](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L387)

Applies 4.0's request-body rules: a body is sent as written, or the call
fails before anything is sent (`rejected`, attempt 1, passed to `onError`,
never retried).

- Only `undefined` means "no body". `null` is sent as the JSON document
  `null` (the text `null` with `bodyType: "text"`; `"form"`, `"raw"` and
  `"urlencoded"` refuse it as `body-type-mismatch`).
- A body with `GET` or `HEAD`, `null` included, fails with
  `body-not-allowed`: `fetch` itself refuses one.
- A body with `DELETE` or `OPTIONS` is sent, encoded as for any other
  method. Without the flag it is dropped.
- Under `bodyType` `"json"` or `"text"`, a body that would not be sent as
  written fails with `body-type-mismatch`: a function or a symbol, or an
  object that is not a plain object (of any realm whose
  `Object.prototype.constructor` is intact, or of this one, or with no
  prototype),
  an array or a `FormData` of this realm. That covers a `Blob`,
  `ArrayBuffer`, typed array, `URLSearchParams`, `ReadableStream`, `Date`,
  `Map` or class instance, which JSON would silently turn into something
  else (`{}`, a date string, its own fields), and a `FormData` from another
  realm or a polyfill. Send those with `bodyType: "raw"` or `"urlencoded"`,
  or convert them first. Only the body itself is checked, not the values
  inside it. A body whose prototype cannot be read (a revoked `Proxy`, or a
  throwing `getPrototypeOf` trap) fails with `body-encoding`.

The positional overloads already keep a body off `GET`, `HEAD`, `DELETE`
and `OPTIONS`; this is for JavaScript callers and methods chosen at run
time. A body `request()` sends, or `del()` and `options()` take as
`options.body`, follows these rules without the flag.

***

### strictRetry?

> `readonly` `optional` **strictRetry?**: `boolean`

Defined in: [packages/http/src/types.ts:283](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L283)

Applies 4.0's retry rule. By default only failures that can recover are
retried: transport failures (a `2xx` body that could not be read included),
timeouts that carry no status or one of the statuses below, and the
statuses in `DEFAULT_RETRY_STATUSES` (`408`, `429`, `500`, `502`, `503`,
`504`). Any other status (`501`, `505`, a `3xx`, another `4xx`), a `2xx`
body that is not valid JSON and a schema failure fail on the first attempt
unless [FetcherOptions.retryOn](./FetcherOptions#retryon) retries them.

`POST` and `PATCH` are retried by default only when every request the
failed attempt sent with them carried a usable `Idempotency-Key` (printable
ASCII, no space at either end), judged on the request as it is sent: from
[FetcherOptions.idempotencyKey](./FetcherOptions#idempotencykey), `headers`, the target's
`originHeaders` or the client's own request step. A redirect hop to another
origin, which drops the key, counts against it; a hop that becomes a `GET`
needs none. The method judged is the one each request is sent with: a
`GET` a client's request step sends as a `POST` is held to the key, and a
`POST` it sends as a `GET` is not. An attempt that failed before preparing
any request is judged by the call's own method. Without a key, `retryOn`
is told `retryableByDefault: false`
and decides; not even a connection failure is retried, since it does not
say whether the request arrived. `GET`, `HEAD`, `OPTIONS`, `PUT` and
`DELETE` keep the rule above.

With [FetcherOptions.respectRetryAfter](./FetcherOptions#respectretryafter), a `Retry-After` is read on
every status above rather than only on `429` and `503`. One on a status
that only `retryOn` retries is not read.

A failure of the client itself is final, with `kind: "rejected"` and the
reason it had (`circuit-open`, `rate-limited` or `client-error`), and
`retryOn` is not asked: an open circuit or an exhausted limit fails the
same way at once, and a client's own error (a combinator's error from a
client provided with a cast, an `HttpClientError` other than a transport
failure, such as `filterStatusOk`'s) is not a network failure. A
combinator's refusal that reaches the fetcher as Effect's transport failure
(`withRateLimiter` under `failsWith: "HttpClientError"`, on a client
provided with a cast) cannot be told apart from one and stays a retried
`network` failure; provide such a client through `asHttpClient`.

***

### strictUrls?

> `readonly` `optional` **strictUrls?**: `boolean`

Defined in: [packages/http/src/types.ts:459](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L459)

Applies 4.0's input rule: an input that names a scheme other than `http` or
`https` (`file:`, `data:`, `blob:`, `javascript:`, ...) fails pre-flight as
`scheme-not-allowed`, before anything is sent, on every runtime. Without
the flag a server joins it onto the base URL as a relative path
(`<base>/file:///etc/passwd`), and a page sends it as it is.

The scheme is read as the URL parser reads it: leading and trailing
spaces and control characters, and any tab or newline, are ignored, and
letters are matched in any case. So `users:search` and `localhost:8080`
name a scheme; write a relative path with a colon in its first segment as
`./users:search` or `/users:search`. An http(s) URL with whitespace or a
control character before or inside its scheme (`" https://x.test/"`)
fails as `invalid-url`: the URL parser reads it as absolute, but without
the flag a server joins it onto the base as a path. The options are
checked first.

***

### terminalOnError?

> `readonly` `optional` **terminalOnError?**: `boolean`

Defined in: [packages/http/src/types.ts:321](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L321)

Applies 4.0's [FetcherOptions.onError](./FetcherOptions#onerror): it fires exactly once for a
call that fails with a `FetcherError` or `FetcherValidationError`, with the
failure the call ends with (a pre-flight rejection included), after the
last [FetcherOptions.onAttemptError](./FetcherOptions#onattempterror), and never for a call that
succeeds. A call that ends as a defect (a custom client's, say) or is
interrupted gets no terminal `onError` notification, as today, though
`onError` may already have started for the failure it was reporting. Today it also fires for each schema
failure inside the retry cycle, so a final schema failure is reported
twice; a failure of each attempt is `onAttemptError`'s to see.

`onError` then follows the hook rules of `onAttemptError` and `onRetry`. A
promise it returns is awaited and an Effect run, within the call and inside
the package's span. A throw, rejection, failure or defect of it is
recorded on that span by the hook's name only (`resq.http.hook_failed`)
and dropped, so the call still fails with its own error. Like the other
hooks' Effects, one it returns must need no services: one that needs a
service dies for the missing service, which is recorded and dropped the
same way. Its wait counts against the [FetcherOptions.deadline](./FetcherOptions#deadline) and
ends with the [FetcherOptions.signal](./FetcherOptions#signal): the call never outlives the
deadline for it, so a `deadline` failure decided early (the next wait
would not fit) leaves it the time up to the deadline. Once the deadline
passes or the signal fires (at once, if either already has), the call
stops waiting, interrupts the hook's Effect in the background and fails
with its own error; the hook's synchronous part has always run by then. A call rejected before its first attempt (in
pre-flight, or for a body that cannot be encoded) has no deadline or
signal running yet, so it waits for `onError` however long that takes. One
rejected in pre-flight has no span of its own either: a failure of
`onError` there is dropped without a record, rather than marked on a span
of the caller's.

A throw from [FetcherOptions.retryOn](./FetcherOptions#retryon) is isolated the same way: the
attempt is not retried, the call fails with that attempt's own error, and
the span records `retryOn`. `onError` and `retryOn`, when set, must then be
functions, as the other hooks must: anything else fails pre-flight with
`invalid-option` instead of failing when the call first reaches it.
