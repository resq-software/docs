# Function: rejectRequestInit()

> **rejectRequestInit**(`init`, `options`): `object`

Defined in: [packages/http/src/request-call.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L100)

**`Internal`**

Refuses a `request()` given something other than an options object it can
read. The URL is unknown, so the error reports `""`.

## Parameters

### init

`unknown`

### options

[`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

The run's options: the client's defaults alone, when it has some.

## Returns

### \_tag

> `readonly` **\_tag**: `"Rejected"`

### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError)

### terminalOnError

> `readonly` **terminalOnError**: `boolean`

Whether `future.terminalOnError` is on, so `onError` runs as a hook for
the rejection. `false` when `future` itself is invalid.
