# Interface: RetryContext

Defined in: [packages/http/src/types.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L53)

What [FetcherOptions.retryOn](./FetcherOptions#retryon) receives after a failed attempt.

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: [packages/http/src/types.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L61)

The attempt that just failed, counting from `1`.

***

### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

Defined in: [packages/http/src/types.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L55)

The attempt's failure.

***

### isBrowser

> `readonly` **isBrowser**: `boolean`

Defined in: [packages/http/src/types.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L73)

Whether the request runs in a browser (a `window` global exists).

***

### method

> `readonly` **method**: `"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

Defined in: [packages/http/src/types.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L59)

The request's method.

***

### retryableByDefault

> `readonly` **retryableByDefault**: `boolean`

Defined in: [packages/http/src/types.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L71)

The built-in decision: `true` for network errors, timeouts, `429`, `5xx` and
unparseable `2xx` bodies; `false` for `3xx`, other `4xx` and schema failures.
Under `future.strictRetry` it is 4.0's decision instead (see
[FutureOptions.strictRetry](./FutureOptions#strictretry)): `true` only for the statuses in
`DEFAULT_RETRY_STATUSES`, network errors and timeouts, and `false` for a
`POST` or `PATCH` (or any request the client sent with a method that is not
idempotent) sent without an idempotency key.

***

### status

> `readonly` **status**: `number` \| `undefined`

Defined in: [packages/http/src/types.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L57)

HTTP status of the failure, when a response (or its headers) arrived.
