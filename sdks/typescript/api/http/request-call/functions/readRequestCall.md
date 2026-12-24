# Function: readRequestCall()

> **readRequestCall**(`init`, `redactedQueryNames`): \{ `_tag`: `"Rejected"`; `error`: [`FetcherError`](../../errors/classes/FetcherError); `terminalOnError`: `boolean`; \} \| [`RequestCall`](../interfaces/RequestCall)

Defined in: [packages/http/src/request-call.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L120)

**`Internal`**

Reads `url`, `method`, `params` and `body` from a `request()` object, once
each and in that order, and checks the first three; the body is checked
when it is encoded, under 4.0's rules.

## Parameters

### init

[`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

The run's options, as `readOnce` (and a client's merge) wrap
  them: the object `request()` was given.

### redactedQueryNames

readonly (`string` \| `RegExp`)[]

Names to redact in a refusal's URL.

## Returns

### Type Literal

\{ `_tag`: `"Rejected"`; `error`: [`FetcherError`](../../errors/classes/FetcherError); `terminalOnError`: `boolean`; \}

#### \_tag

> `readonly` **\_tag**: `"Rejected"`

#### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError)

#### terminalOnError

> `readonly` **terminalOnError**: `boolean`

Whether `future.terminalOnError` is on, so `onError` runs as a hook for
the rejection. `false` when `future` itself is invalid.

***

[`RequestCall`](../interfaces/RequestCall)
