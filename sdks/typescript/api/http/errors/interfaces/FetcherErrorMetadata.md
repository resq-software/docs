# Interface: FetcherErrorMetadata

Defined in: [packages/http/src/errors.ts:167](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L167)

Optional diagnostic metadata attached to a [FetcherError](../classes/FetcherError).

## Properties

### abortReason?

> `readonly` `optional` **abortReason?**: `unknown`

Defined in: [packages/http/src/errors.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L186)

On an `aborted` failure, the signal's `reason`, of any type.

***

### bodyExcerpt?

> `readonly` `optional` **bodyExcerpt?**: `string`

Defined in: [packages/http/src/errors.ts:192](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L192)

On a `status` or `parse` failure, the body text as read, cleaned of control
characters and capped at `maxErrorBodyChars`. A body cut at
`maxErrorBodyBytes` ends in `...`.

***

### cause?

> `readonly` `optional` **cause?**: `unknown`

Defined in: [packages/http/src/errors.ts:173](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L173)

The failure that led to this one, exposed as the standard `Error.cause`.

***

### contentType?

> `readonly` `optional` **contentType?**: `string`

Defined in: [packages/http/src/errors.ts:194](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L194)

On a `parse` failure, the response's `Content-Type`, cleaned and capped.

***

### deadlineMs?

> `readonly` `optional` **deadlineMs?**: `number`

Defined in: [packages/http/src/errors.ts:184](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L184)

On a `deadline` failure, the `deadline` that elapsed, in milliseconds.

***

### headers?

> `readonly` `optional` **headers?**: [`FetcherErrorHeaders`](../type-aliases/FetcherErrorHeaders)

Defined in: [packages/http/src/errors.ts:215](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L215)

On a `status` failure: the response's headers named in
[STATUS\_ERROR\_HEADERS](../variables/STATUS_ERROR_HEADERS). The error keeps a frozen copy of those names
whose value is a string; it does not redact them, so a caller building one
redacts any URL first, as the fetcher does.

***

### kind?

> `readonly` `optional` **kind?**: [`FetcherErrorKind`](../type-aliases/FetcherErrorKind)

Defined in: [packages/http/src/errors.ts:178](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L178)

The kind of failure. Defaults to `status` when a status is given and to
`transport` otherwise.

***

### limit?

> `readonly` `optional` **limit?**: `number`

Defined in: [packages/http/src/errors.ts:196](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L196)

On a `too-large` failure, the `maxResponseBytes` the body went over.

***

### location?

> `readonly` `optional` **location?**: `string`

Defined in: [packages/http/src/errors.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L208)

Under `future.checkedRedirects`, on a `redirect-limit` failure: where the
redirect not followed pointed, absolute and redacted like the request URL.

***

### reason?

> `readonly` `optional` **reason?**: [`FetcherErrorReason`](../type-aliases/FetcherErrorReason)

Defined in: [packages/http/src/errors.ts:180](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L180)

Why a `rejected` or `transport` failure happened.

***

### received?

> `readonly` `optional` **received?**: `number`

Defined in: [packages/http/src/errors.ts:201](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L201)

On a `too-large` failure, the declared `Content-Length` (when `source` is
`content-length`) or the bytes read when reading stopped (`stream`).

***

### retryAfterMs?

> `readonly` `optional` **retryAfterMs?**: `number`

Defined in: [packages/http/src/errors.ts:171](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L171)

Server-requested wait duration in milliseconds parsed from a `Retry-After` header.

***

### source?

> `readonly` `optional` **source?**: [`FetcherErrorSizeSource`](../type-aliases/FetcherErrorSizeSource)

Defined in: [packages/http/src/errors.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L203)

On a `too-large` failure, where `received` came from.

***

### timeoutMs?

> `readonly` `optional` **timeoutMs?**: `number`

Defined in: [packages/http/src/errors.ts:182](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L182)

On a `timeout` failure, the `timeout` that elapsed, in milliseconds.

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: [packages/http/src/errors.ts:169](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L169)

Active Effect span trace ID, or upstream `traceparent` trace ID when present.
