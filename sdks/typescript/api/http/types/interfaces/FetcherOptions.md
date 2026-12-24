# Interface: FetcherOptions\<T\>

Defined in: [packages/http/src/types.ts:470](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L470)

Configuration for a single [fetcher](../../fetcher/functions/fetcher) call (and the verb helpers built on
it). Every field is optional; the defaults listed per member apply when it is
omitted.

## Type Parameters

### T

`T` = `unknown`

The decoded response type. Bound to [schema](#schema) when one is
  supplied (the schema's output type), otherwise defaults to `unknown`.

## Properties

### allowedHosts?

> `optional` **allowedHosts?**: readonly [`HostPattern`](../../url/type-aliases/HostPattern)[]

Defined in: [packages/http/src/types.ts:958](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L958)

Optional list of allowed hosts (e.g. `['api.example.com']` or `['*.example.com']`).
If provided, requests to other hosts fail with FetcherError.

Applies to absolute URLs and to relative paths that resolve off the base
origin (such as `//other.example` in a browser); a plain relative path on the
base origin is not checked. The check is made again on the URL the client
actually sends, after any rewriting by a custom client. With a host list set,
a URL that leaves the base origin must be `http(s)`. Outside browsers,
redirects are followed by the fetcher and every hop is checked (up to
[maxRedirects](#maxredirects)).

NOTE: This offers basic hostname-based security filtering. It does not protect against
advanced DNS rebinding or IP-based bypasses (e.g., alternative IP encodings, IPv6 vs IPv4)
unless such filtering is enabled at the lower network transport or HttpClient layer.

***

### baseUrl?

> `optional` **baseUrl?**: [`BaseUrl`](../../url/type-aliases/BaseUrl)

Defined in: [packages/http/src/types.ts:822](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L822)

Where relative paths resolve: an absolute `http(s)` URL, or a function called
each time the request runs. Replaces the default (no prefix in a browser or
web worker; otherwise `VITE_SITE_URL`, `SITE_URL`, then
`http://localhost:5173`). A base
with a path keeps it: `"https://api.example.com/v1"` + `"/users"` requests
`/v1/users`. See [BaseUrl](../../url/type-aliases/BaseUrl). The run reads every option before it
calls a function here, and uses what it read, so a function that changes
the options affects the next run, not the current one.

***

### blockedHosts?

> `optional` **blockedHosts?**: readonly [`HostPattern`](../../url/type-aliases/HostPattern)[]

Defined in: [packages/http/src/types.ts:968](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L968)

Optional list of blocked hosts (e.g. `['localhost', '127.0.0.1']`).
If provided, requests to these hosts fail with FetcherError. Checked in the
same places as [allowedHosts](#allowedhosts), redirects included.

NOTE: This offers basic hostname-based security filtering. It does not protect against
advanced DNS rebinding or IP-based bypasses (e.g., alternative IP encodings, IPv6 vs IPv4)
unless such filtering is enabled at the lower network transport or HttpClient layer.

***

### bodyType?

> `optional` **bodyType?**: `"json"` \| `"text"` \| `"form"` \| `"raw"` \| `"urlencoded"`

Defined in: [packages/http/src/types.ts:917](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L917)

Encoding for a request body on `POST`/`PUT`/`PATCH` (and on
`DELETE`/`OPTIONS` under [FutureOptions.strictBody](./FutureOptions#strictbody)). Without that
flag, a `null` or `undefined` body means no body; with it, only
`undefined` does.

- `"json"` (default) sends `JSON.stringify` of the body as `application/json`.
- `"text"` sends `JSON.stringify` of objects or `String(...)` of primitives
  as `text/plain`.
- `"form"` **requires** a FormData body.
- `"raw"` sends a [RawBody](../type-aliases/RawBody) as it is: a string as `text/plain`, bytes
  as `application/octet-stream`, a `Blob` with its own type (or
  `application/octet-stream`). Bytes are copied when the call runs, so every
  attempt sends the same ones.
- `"urlencoded"` sends a [UrlEncodedBody](../type-aliases/UrlEncodedBody) as
  `application/x-www-form-urlencoded`, read when the call runs.

A body that does not fit its `bodyType` fails the call before anything is
sent (`body-type-mismatch`), as does one that cannot be serialised or read
(`body-encoding`: a cycle, a `BigInt`, a detached buffer, a getter that
throws), with the original error as `cause` and nothing of the body in the
message. Any other value of this option fails pre-flight
(`invalid-option`).

A FormData body is always sent as multipart regardless of this
field, and any `Content-Type` set through [headers](#headers) or
[originHeaders](#originheaders) is dropped for it, so the runtime can add the
multipart boundary. For every other body, a `Content-Type` from
[headers](#headers) replaces the one the body type sets.

***

### deadline?

> `optional` **deadline?**: `number`

Defined in: [packages/http/src/types.ts:694](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L694)

Optional end-to-end request deadline in **milliseconds** spanning the initial
attempt plus all retries and backoff waits. Unlike [timeout](#timeout) (which
bounds a single attempt), elapsing `deadline` immediately aborts any in-flight
attempt or retry sleep and fails with a [FetcherError](../../errors/classes/FetcherError)
(`"Request exceeded deadline"`). A retry wait that would end at or after the
deadline is not slept: the call fails right away. The deadline error keeps the
last real failure: its `status`, `responseData` and `retryAfterMs` are copied
from it and the failure itself is the error's `cause`. A non-negative number,
or `Infinity` for none.

***

### future?

> `optional` **future?**: [`FutureOptions`](./FutureOptions)

Defined in: [packages/http/src/types.ts:875](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L875)

Opt-ins to 4.0 behaviour, each `false` by default. `strictRetry` applies
4.0's retry rule, `terminalOnError` 4.0's `onError` (once per failed
call, following the hook rules), `bodyFreeMessages` 4.0's error text
(no upstream body in messages or serialised errors), `strictBody`
4.0's request-body rules (sent as written, or refused), `boundedDefaults`
4.0's defaults (size limits, jittered and capped backoff, no endless
retries), `checkedRedirects` 4.0's redirect handling (every redirect
followed and checked outside browser pages), and `strictUrls` 4.0's input
rule (no scheme but http(s)); see [FutureOptions](./FutureOptions). Checked and read once in
pre-flight: any other value, an unknown flag (own or inherited, so a class
may hold nothing but flags) or a getter that throws fails with
`invalid-option`, so a misspelt flag cannot leave today's behaviour in
place unnoticed. A flag added in a later 3.x release is unknown to this
one. The option is removed in 4.0.

***

### headers?

> `optional` **headers?**: `Record`\<`string`, `string`\>

Defined in: [packages/http/src/types.ts:764](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L764)

Extra request headers, merged onto the built request. Later duplicate keys win over defaults.

***

### idempotencyKey?

> `optional` **idempotencyKey?**: `string` \| `true`

Defined in: [packages/http/src/types.ts:811](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L811)

Sends an `Idempotency-Key` header so a server can tell a retried request
from a new one and apply it once. A string is sent as given; `true` makes a
new v4 UUID (from `crypto.randomUUID`, or `crypto.getRandomValues` where
that is missing).

The call has one key, made when the effect runs: it is the same on every
retry and on redirect hops to the first request's origin, and running the
same effect again makes a new one (for `true`). A hop to another origin goes
without it. Outside browsers and workers the fetcher follows redirects
itself to do so; in a browser page or worker the browser follows them and
the key goes with every hop, as the page's own headers do. With the option
set it is the call's only key: an `Idempotency-Key` from
`FetchHttpClient.RequestInit` or added by a custom client is replaced on the
first origin and removed from hops to any other.

Before anything is sent, a call fails with `invalid-option` for a value
other than `true` or a non-empty string of printable ASCII with no space at
either end, for `true` where neither source of randomness exists, and for a
key that differs from an `Idempotency-Key` set by hand in [headers](#headers) or
[originHeaders](#originheaders) (`true` always would). A matching key in [headers](#headers)
is sent once, scoped like the option's; a matching one in [originHeaders](#originheaders)
still goes to the origin it names. A key set only in [headers](#headers), without
this option, is sent as it is today, to every hop. A same-origin hop keeps
the key whatever its method (a `GET` after a `303` included).

The key alone does not change which requests are retried: in 3.x a `POST`
is retried like any method once [retries](#retries) is set. Servers that follow
the IETF draft (`draft-ietf-httpapi-idempotency-key-header`) expect a
structured-field string: the key in double quotes, with `\` and `"` inside
escaped. A string key is sent exactly as given, so it can carry that form;
the UUID made for `true` is sent unquoted.

***

### maxErrorBodyBytes?

> `optional` **maxErrorBodyBytes?**: `number`

Defined in: [packages/http/src/types.ts:746](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L746)

Most bytes of a non-2xx body the fetcher reads for the error. The reader
stops there and cancels the rest; the call still fails as the status
failure, with its status, `Retry-After` and retry rules unchanged.
`bodyExcerpt` and the message hold the text read, ending in `...`, and a
body cut short is not parsed, so `responseData` is absent. Bytes are counted
as for `maxResponseBytes`. A non-negative integer, or `Infinity` (the
default, or 64 KiB under `future.boundedDefaults`) to read the whole body; `maxErrorBodyChars` still caps the text
kept.

***

### maxErrorBodyChars?

> `optional` **maxErrorBodyChars?**: `number`

Defined in: [packages/http/src/types.ts:721](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L721)

Most characters of an upstream response body kept on a [FetcherError](../../errors/classes/FetcherError):
in a non-2xx error's `message`, and as `responseData.responseText` when a
2xx body is not valid JSON. Longer text is cut and ends with `...`. A
non-negative integer, or `Infinity` to keep everything; defaults to `2000`.
Parsed JSON in `responseData` is never cut.

***

### maxRedirects?

> `optional` **maxRedirects?**: `number`

Defined in: [packages/http/src/types.ts:831](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L831)

Most redirects followed when the fetcher follows them itself (see
[originHeaders](#originheaders), [allowedHosts](#allowedhosts), and
[FutureOptions.checkedRedirects](./FutureOptions#checkedredirects), under which it follows every
redirect outside browser pages); one more fails the call. A
non-negative integer; defaults to `20`, the Fetch standard's limit. `0`
fails on any redirect.

***

### maxResponseBytes?

> `optional` **maxResponseBytes?**: `number`

Defined in: [packages/http/src/types.ts:735](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L735)

Most bytes of a `2xx` body the fetcher reads. Going over it cancels the
body, which releases the connection, and fails the call with a final
[FetcherError](../../errors/classes/FetcherError) of kind `too-large` (with `limit`, `received` and
`source`): it is not retried, and `retryOn` is not asked.

Bytes are counted as they arrive, after any decompression the HttpClient
does. A `Content-Length` above the limit fails before a byte is read, unless
the body is compressed (the header then counts encoded bytes). A response
with no body (`HEAD`, `204`, `205`) reads as empty under any limit. A
non-negative integer, or `Infinity` (the default, or 10 MiB under
`future.boundedDefaults`) for no limit.

***

### maxRetryAfter?

> `optional` **maxRetryAfter?**: `number`

Defined in: [packages/http/src/types.ts:713](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L713)

Longest `Retry-After` in **milliseconds** the fetcher will wait out when
[respectRetryAfter](#respectretryafter) is enabled; anything longer fails fast instead of
sleeping. Prevents a misconfigured or malicious upstream from stalling a caller
indefinitely. A non-negative number, or `Infinity` for no limit; defaults to
`60000` (60 s).

***

### maxRetryDelay?

> `optional` **maxRetryDelay?**: `number`

Defined in: [packages/http/src/types.ts:508](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L508)

Most milliseconds the computed backoff may reach. The doubled
[retryDelay](#retrydelay) is capped first and then jittered (see
[retryJitter](#retryjitter)), so late retries stay spread out below the cap. A
server's `Retry-After` is never capped; [maxRetryAfter](#maxretryafter) still decides
whether it is waited out. A non-negative number, or `Infinity` (the
default, or `30000` under `future.boundedDefaults`) for no cap.

***

### onAttempt?

> `optional` **onAttempt?**: (`event`) =&gt; [`FetcherHookResult`](../type-aliases/FetcherHookResult)

Defined in: [packages/http/src/types.ts:647](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L647)

Called before every attempt is sent, with [AttemptEvent](./AttemptEvent): the
attempt, the method and the redacted URL. The attempt starts once it has
finished, so a slow hook delays the send. Its time counts against
[deadline](#deadline) but not [timeout](#timeout), which starts with the send.
Redirect hops are part of their attempt. It does not fire for a call
rejected before its first attempt (a pre-flight rejection or a body that
cannot be encoded). Its other rules, including what it may return and how
its failures are handled, are [onAttemptError](#onattempterror)'s. The order within a
call is fixed: `onAttempt`, then `onAttemptError`, then `onRetry` or
`onError`, then [onSettled](#onsettled). Under [originLimit](../../origin-limit/functions/originLimit) it runs once
the attempt holds its permit, so a call it awaits to the same origin
through the same limit needs a second permit: give such calls their own
limit, or none.

#### Parameters

##### event

[`AttemptEvent`](./AttemptEvent)

#### Returns

[`FetcherHookResult`](../type-aliases/FetcherHookResult)

***

### onAttemptError?

> `optional` **onAttemptError?**: (`error`, `context`) =&gt; [`FetcherHookResult`](../type-aliases/FetcherHookResult)

Defined in: [packages/http/src/types.ts:619](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L619)

Called after every attempt that fails, with its failure and
[AttemptErrorContext](./AttemptErrorContext) (the attempt, the retries left and whether the
fetcher will retry). It runs after the retry decision ([retryOn](#retryon)
included), then [onRetry](#onretry) runs if the fetcher retries, or
[onError](#onerror) if the call fails. The call fails with the last attempt's
failure, except when the next wait would pass the [deadline](#deadline): it then
fails with a `deadline` error that keeps that failure as its `cause`.

It fires only for an attempt that ends in a failure of its own. It does not
fire for a call rejected before its first attempt (a pre-flight rejection or
a body that cannot be encoded), or for an attempt that the [deadline](#deadline)
or the [signal](#signal) cuts off: [onError](#onerror) still reports those calls.
An attempt that the host lists refuse at the send step (a custom client that
retargets the request to a blocked host, or a refused redirect) has begun,
so it does fire, with a `rejected` error, though nothing was sent.

Like [onRetry](#onretry), it only observes: it cannot change the request or the
outcome. It may return nothing, a promise or an Effect that needs no
services ([FetcherHookResult](../type-aliases/FetcherHookResult)), and the call waits for it before it
goes on. Its time counts against [deadline](#deadline) but not [timeout](#timeout):
once the hooks finish, a wait that no longer fits fails at once with the
`deadline` error. The deadline and the signal still end it, without waiting
for it to stop: it is interrupted in the background, where an Effect marked
uninterruptible runs on until it finishes. If it throws, rejects or
fails, the call goes on as if it had returned: the package's span records
the hook's name under `resq.http.hook_failed` and in a span event, never
the failure itself. An interruption inside it still ends the call.

The errors it receives have redacted URLs, but until 4.0 their messages and
`responseData` can still quote the response body, as [onError](#onerror)'s do,
unless [FutureOptions.bodyFreeMessages](./FutureOptions#bodyfreemessages) is set: their messages and
serialised form then hold none, and only `responseData`, `bodyExcerpt` and
a validation error's `problems` keep it.

#### Parameters

##### error

[`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

##### context

[`AttemptErrorContext`](./AttemptErrorContext)

#### Returns

[`FetcherHookResult`](../type-aliases/FetcherHookResult)

***

### onError?

> `optional` **onError?**: (`error`) =&gt; `void`

Defined in: [packages/http/src/types.ts:583](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L583)

Callback fired with the failing error. May be invoked **more than once** for
a single call: once per rejected schema decode inside the retry cycle (see
[schema](#schema)) and once again when the effect ultimately fails. "Ultimately
fails" includes pre-flight rejections that never reach the network: an
invalid option, base URL or URL, an [FetcherOptions.allowedHosts](#allowedhosts) /
[FetcherOptions.blockedHosts](#blockedhosts) rejection, a `bodyType: "form"` mismatch
and a request-body serialisation failure. Runs
synchronously for its side effects; its return value is discarded and it is
never awaited, so a rejection from an `async` callback goes unhandled: catch
inside it. Throwing from it propagates out of the fetch as a defect; the
package's span records only a fixed phrase for it.

Under `future.terminalOnError` it fires exactly once for a call that fails
with a typed error, with the failure the call ends with, and follows the
hook rules of
[onAttemptError](#onattempterror): what it returns is waited for within the call, and
a failure of it is recorded by name and dropped (see
[FutureOptions.terminalOnError](./FutureOptions#terminalonerror)).

#### Parameters

##### error

`unknown`

#### Returns

`void`

***

### onRetry?

> `optional` **onRetry?**: (`event`) =&gt; [`FetcherHookResult`](../type-aliases/FetcherHookResult)

Defined in: [packages/http/src/types.ts:631](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L631)

Called before every wait between attempts, with [RetryEvent](./RetryEvent): the
attempt that failed, the one that follows, the wait in milliseconds and the
failure. It runs after [onAttemptError](#onattempterror), and the wait starts once it
has finished, so a slow hook delays the next attempt. It never runs when the
fetcher does not retry. Its other rules, including what it may return and
how its failures are handled, are [onAttemptError](#onattempterror)'s.

#### Parameters

##### event

[`RetryEvent`](./RetryEvent)

#### Returns

[`FetcherHookResult`](../type-aliases/FetcherHookResult)

***

### onSettled?

> `optional` **onSettled?**: (`event`) =&gt; [`FetcherHookResult`](../type-aliases/FetcherHookResult)

Defined in: [packages/http/src/types.ts:670](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L670)

Called exactly once per call, when it has ended, with [SettledEvent](./SettledEvent):
the outcome (`"success"`, `"failure"` or `"interrupted"`), the attempts,
the duration, and the status and error when there are some. It runs after
[onError](#onerror), pre-flight rejections included, and before the call
resolves or fails, so it cannot change the outcome.

What it returns (a promise, or an Effect that needs no services) is waited
for, within what is left of the [deadline](#deadline) (for a call that ended
before its first attempt, the `deadline` counted from the start of the
call) and until the [signal](#signal) fires: once either ends the wait, the
call ends with the outcome it reported, and the hook is interrupted in the
background. With neither, the wait has no bound. An interrupted call starts
it but does not wait for it: it runs on in the background. If it throws,
rejects, fails or interrupts itself, the call ends as if it had returned.
Unlike the other hooks, a failure of it is not recorded on a span: it runs
after the package's span has ended.

The event reports the call's own outcome. If the caller interrupts the call
while it waits for the hook, the caller sees the interruption, and the
event already given is not replaced.

#### Parameters

##### event

[`SettledEvent`](./SettledEvent)

#### Returns

[`FetcherHookResult`](../type-aliases/FetcherHookResult)

***

### originHeaders?

> `optional` **originHeaders?**: `Readonly`\<`Record`\<`string`, `Readonly`\<`Record`\<`string`, `string`\>\>\>\>

Defined in: [packages/http/src/types.ts:777](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L777)

Headers sent only to one exact origin, for values such as a deployment
bypass token that must never reach another host. Keyed by origin
(`{ "https://app.example.com": { "x-bypass": token } }`); see
[OriginHeaders](../../url/type-aliases/OriginHeaders) for how keys are matched. Applied after
[headers](#headers), so they win on a clash.

Redirects are checked: outside browsers the fetcher follows them itself (up
to [maxRedirects](#maxredirects)) and adds the headers only to hops on a matching
origin. Browsers and workers hide a redirect's target, so there a request
with origin headers fails on any redirect instead of following it.

***

### originLimit?

> `optional` **originLimit?**: [`OriginLimit`](../../origin-limit/type-aliases/OriginLimit)

Defined in: [packages/http/src/types.ts:532](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L532)

A per-origin limit from [originLimit](../../origin-limit/functions/originLimit), shared by every call given
it: at most its `concurrency` attempts in flight to one origin at a time.
A permit covers one attempt, its redirect hops and the body read included,
and is released before the backoff sleep; it is keyed by the first
request's origin. Waiting for one counts against [deadline](#deadline), not
[timeout](#timeout). Past its `maxQueue` waiting calls, a call fails at once as
`rejected` with reason `concurrency-limited`. A retry takes its permit when
its attempt starts, after [onRetry](#onretry) has announced it, so a retry the
limit refuses was announced but never sent. Anything else fails pre-flight
as `invalid-option`. No limit by default.

***

### redactedQueryParams?

> `optional` **redactedQueryParams?**: readonly (`string` \| `RegExp`)[]

Defined in: [packages/http/src/types.ts:762](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L762)

Additional query-parameter names or regular expressions whose values should be
redacted in error messages, [FetcherError.url](../../errors/classes/FetcherError#url), and trace span attributes
(in addition to [DEFAULT\_REDACTED\_QUERY\_PARAMS](../../observability/variables/DEFAULT_REDACTED_QUERY_PARAMS) and the active fiber's
`UrlParams.CurrentRedactedNames`). Strings match a parameter name exactly and
case-insensitively; a `RegExp` is tested against the decoded name. The same
rules apply to `key=value` pairs in the URL fragment. The unredacted URL is
still sent on the wire.

Anything but an array of names and `RegExp`s (or `null`, for none) fails the
call as `invalid-option` before anything is sent. The array is read once,
by index, and copied, each `RegExp` as a new `RegExp` with the same source
and flags: one that only looks like a `RegExp` (a `Proxy` around one, say)
is refused, and one whose `exec` was replaced matches as a plain one.

***

### respectRetryAfter?

> `optional` **respectRetryAfter?**: `boolean`

Defined in: [packages/http/src/types.ts:705](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L705)

When `true` (default), retries on `429` and `503` responses (on every status
the rule retries under `future.strictRetry`) wait at least the
duration requested by the server's `Retry-After` header (delta-seconds or HTTP
date), i.e. `max(backoff, Retry-After)`. A `Retry-After` longer than
[maxRetryAfter](#maxretryafter) is **not** waited out or truncated: retrying stops
immediately and the call fails with the real HTTP error (status,
`responseData` and `retryAfterMs` intact). Set to `false` to ignore
`Retry-After` and use pure exponential backoff.

***

### responseType?

> `optional` **responseType?**: [`ResponseType`](../type-aliases/ResponseType)

Defined in: [packages/http/src/types.ts:941](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L941)

How a `2xx` body is read; a status failure's body is read as before,
whatever this says.

- `"json"` (default) parses it as JSON: an empty body is `null`, and a body
  that is not JSON fails as `parse`.
- `"text"` decodes it as a string, with the `charset` the `Content-Type`
  names when it is a label `TextDecoder` knows, and UTF-8 otherwise (a
  leading byte-order mark dropped, malformed bytes replaced). An empty body
  is `""`.
- `"bytes"` returns it as a `Uint8Array` of its own, exactly the body's
  length. An empty body is an empty array.
- `"void"` does not read it, and the call resolves to `undefined`. A fetch
  body is cancelled at once; on any other backend the body goes when the
  attempt ends, as every response does. Nothing is read, so
  `maxResponseBytes` does not apply.

`"json"`, `"text"` and `"bytes"` read within [maxResponseBytes](#maxresponsebytes). A
[schema](#schema) validates the value read (the parsed JSON, the string, the
bytes or `undefined`). The plain verbs type the result as the type reads
it (`string`, `Uint8Array`, `void`) when this is a literal; with a schema,
as the schema's type. Any other value fails pre-flight (`invalid-option`).

***

### retries?

> `optional` **retries?**: `number`

Defined in: [packages/http/src/types.ts:481](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L481)

Number of **additional** attempts after the first; total attempts are
`retries + 1`. A non-negative integer, or `Infinity` (stopped only by
[deadline](#deadline), which `future.boundedDefaults` then requires to be
finite); defaults to `0` (no retry). Retries are filtered: by
default a `429` is retried while `3xx`, other `4xx` responses and
[FetcherValidationError](../../errors/classes/FetcherValidationError) are not; `future.strictRetry` narrows that
to 4.0's rule (see [FutureOptions.strictRetry](./FutureOptions#strictretry)), and [retryOn](#retryon)
replaces either.

***

### retryBudget?

> `optional` **retryBudget?**: [`RetryBudget`](../../retry-budget/type-aliases/RetryBudget)

Defined in: [packages/http/src/types.ts:519](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L519)

A retry budget from [retryBudget](../../retry-budget/functions/retryBudget), shared by every call given it, so
many calls failing together cannot multiply the load on a struggling
service. Each retry takes a token, and with none left the retry is vetoed:
`onAttemptError` sees `willRetry: false` and the call fails with that
attempt's own error. A call that ends with an answer the service gave
properly earns tokens back. A budget only removes retries; it never adds
one, and [retryOn](#retryon) cannot override it. Anything else fails pre-flight
as `invalid-option`. No budget by default.

***

### retryDelay?

> `optional` **retryDelay?**: `number`

Defined in: [packages/http/src/types.ts:488](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L488)

Base delay in **milliseconds** for the exponential backoff — the wait
doubles per retry (`retryDelay`, `2 × retryDelay`, ...), not a fixed gap.
A finite, non-negative number; defaults to `1000`. Ignored when
[retries](#retries) is `0`.

***

### retryJitter?

> `optional` **retryJitter?**: `"none"` \| `"full"`

Defined in: [packages/http/src/types.ts:499](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L499)

How much of the computed backoff to wait. `"none"` (the default, except
under `future.boundedDefaults`, where it is `"full"`) waits all of it. `"full"` waits a random share of it, from `0` up to the capped
backoff ("full jitter"), so clients that failed together do not retry
together. The share comes from Effect's `Random` service, so a test can
seed it with `Random.withSeed` or provide its own; a share outside `[0, 1]`
is clamped into it, and one that is not a finite number counts as `1`.

A server's `Retry-After` is never jittered: the wait is at least that long.

***

### retryOn?

> `optional` **retryOn?**: (`context`) =&gt; `boolean`

Defined in: [packages/http/src/types.ts:562](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L562)

Decides whether a failed attempt is retried, replacing the built-in rule
(whose verdict it receives as `retryableByDefault`, so it can narrow or widen
it). For example, to stop retrying `429` in the browser:
`retryOn: (c) => c.retryableByDefault && !(c.isBrowser && c.status === 429)`.

It is consulted only while retries remain, and it cannot override the limits
around it: [retries](#retries), [deadline](#deadline), a `Retry-After` beyond
[maxRetryAfter](#maxretryafter), and failures that are final by nature (a refused
redirect). It runs synchronously; if it throws, the call ends with that
exception as a defect, as for [onError](#onerror). The package's span records
only a fixed phrase for it, so an exception that quotes the upstream body
never reaches a tracer. Under `future.terminalOnError` a throw is isolated
instead: the attempt is not retried, the call fails with that attempt's own
error, and the span records the hook's name only (see
[FutureOptions.terminalOnError](./FutureOptions#terminalonerror)).

A `3xx` that reaches it (a `304` or another `3xx` that is not a redirect, a
redirect with no `Location`, or any `3xx` from a client that does not follow
redirects) has `retryableByDefault: false`: asking again returns the same
answer. A redirect the fetcher refuses or cannot follow (past
[maxRedirects](#maxredirects), an invalid `Location`, a refused host) is final and
never reaches it.

Under `future.strictRetry` it is told 4.0's verdict instead: `false` for a
`POST` or `PATCH` without an idempotency key, and for failures that cannot
recover. A failure of the client itself is then final and never reaches it
(see [FutureOptions.strictRetry](./FutureOptions#strictretry)).

#### Parameters

##### context

[`RetryContext`](./RetryContext)

#### Returns

`boolean`

***

### schema?

> `optional` **schema?**: [`SyncSchema`](../type-aliases/SyncSchema)\<`T`\>

Defined in: [packages/http/src/types.ts:838](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L838)

Effect Schema used to decode and validate the response body. When present,
the resolved value is the schema's output type and a decode failure fails
the effect with [FetcherValidationError](../../errors/classes/FetcherValidationError); when absent, the raw parsed
body is returned unchecked as `T`.

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [packages/http/src/types.ts:886](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L886)

Cancels the call when it fires, wherever the call is: before the first
send (nothing is sent), with the headers pending, while the body arrives,
or during a wait before a retry. The call fails with a final
[FetcherError](../../errors/classes/FetcherError) of kind `aborted` whose `abortReason` is the signal's
`reason`. Pre-flight checks come first. The listener is removed when the
call ends. Interrupting the fiber cancels the call as well, as an
interruption. A value that is not an `AbortSignal` fails pre-flight
(`invalid-option`).

***

### timeout?

> `optional` **timeout?**: `number`

Defined in: [packages/http/src/types.ts:682](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L682)

Per-attempt timeout in **milliseconds** — applied to each retry attempt
independently, not to the call as a whole. The budget covers the whole
attempt: receiving the response headers **and** reading the response body
(including an error-status body), across any redirects. A non-negative
number, or `Infinity` for none; defaults to `10000`. Elapsing it fails the
attempt with a [FetcherError](../../errors/classes/FetcherError). `status` is absent unless headers had
already arrived with a non-2xx status, which is kept (with its `Retry-After`)
so a stalled non-429 `4xx` body is not retried and a stalled `429`/`503` body
still waits as the server asked.

***

### tracing?

> `optional` **tracing?**: [`TracingOptions`](./TracingOptions)

Defined in: [packages/http/src/types.ts:858](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L858)

How the call is traced. `{ clientSpan: false }` turns off Effect's own
`HttpClient` span, whose exit holds the raw response, and makes the package
write the trace headers from its own span instead. Checked and read once in
pre-flight: any other value, an unknown key (own or inherited, so a class
may hold nothing but `clientSpan`) or a getter that throws fails
with `invalid-option`. See [TracingOptions](./TracingOptions).

***

### validation?

> `optional` **validation?**: [`ValidationOptions`](./ValidationOptions)

Defined in: [packages/http/src/types.ts:849](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L849)

How [schema](#schema) reports a body it rejects. With `errors: "first"` (the
default) decoding stops at the first problem, so a large failing body costs
little (a union none of whose members accepts the value still reports one
issue per member). With `"all"` it collects every issue into
[FetcherValidationError.issues](../../errors/classes/FetcherValidationError#issues) (64 at most); Effect builds all of
them first, so the cost grows with the body, and `problems` is capped at
8 KiB. Has no effect without a schema. Any other value fails pre-flight
(`invalid-option`). See [ValidationOptions](./ValidationOptions).
