# Interface: RetryPolicy

Defined in: [packages/http/src/retry.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L49)

**`Internal`**

Retry policy resolved from [FetcherOptions](../../types/interfaces/FetcherOptions).

## Properties

### keyedSend

> `readonly` **keyedSend**: `boolean` \| `undefined`

Defined in: [packages/http/src/retry.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L69)

What the failed attempt sent, for 4.0's rule (see `KeyWitness`): `true`
when every request it sent with a method that is not idempotent carried a
usable idempotency key, `false` when one went without, whatever method the
call was made with, and `undefined` when it prepared no request, in which
case [method](#method) decides.

***

### maxRetryAfter

> `readonly` **maxRetryAfter**: `number`

Defined in: [packages/http/src/retry.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L53)

***

### maxRetryDelay

> `readonly` **maxRetryDelay**: `number`

Defined in: [packages/http/src/retry.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L59)

Most milliseconds of computed backoff; never applied to `Retry-After`.

***

### method

> `readonly` **method**: `"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

Defined in: [packages/http/src/retry.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L55)

***

### respectRetryAfter

> `readonly` **respectRetryAfter**: `boolean`

Defined in: [packages/http/src/retry.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L52)

***

### retries

> `readonly` **retries**: `number`

Defined in: [packages/http/src/retry.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L50)

***

### retryDelay

> `readonly` **retryDelay**: `number`

Defined in: [packages/http/src/retry.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L51)

***

### retryJitter

> `readonly` **retryJitter**: `"none"` \| `"full"`

Defined in: [packages/http/src/retry.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L57)

`full` waits a random share of the capped backoff; `none` waits all of it.

***

### retryOn

> `readonly` **retryOn**: ((`context`) =&gt; `boolean`) \| `undefined`

Defined in: [packages/http/src/retry.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L54)

***

### strictRetry

> `readonly` **strictRetry**: `boolean`

Defined in: [packages/http/src/retry.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L61)

`future.strictRetry`: 4.0's rule instead of today's (see defaultVerdict).

***

### terminalOnError

> `readonly` **terminalOnError**: `boolean`

Defined in: [packages/http/src/retry.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L75)

`future.terminalOnError`: a throw from [retryOn](#retryon) is isolated like a
hook's failure (the attempt is not retried and the call fails with its own
error) instead of ending the call as a defect.
