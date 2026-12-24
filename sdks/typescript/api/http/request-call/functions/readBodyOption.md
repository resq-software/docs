# Function: readBodyOption()

> **readBodyOption**(`options`, `input`, `redactedQueryNames`): \{ `_tag`: `"Rejected"`; `error`: [`FetcherError`](../../errors/classes/FetcherError); `terminalOnError`: `boolean`; \} \| [`CallBody`](../../request-body/interfaces/CallBody)

Defined in: [packages/http/src/request-call.ts:179](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L179)

**`Internal`**

Reads `options.body` once, for `del()` and `options()`, which send it under
4.0's rules.

## Parameters

### options

[`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

### input

`string`

The call's URL, redacted before a refusal reports it.

### redactedQueryNames

readonly (`string` \| `RegExp`)[]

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

[`CallBody`](../../request-body/interfaces/CallBody)
