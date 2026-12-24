# Function: rejectCall()

> **rejectCall**(`options`, `message`, `url`, `reason`): `object`

Defined in: [packages/http/src/preflight.ts:235](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L235)

**`Internal`**

Rejects a call whose own arguments cannot be used before pre-flight checks
its options: what `request()` takes beside them (`url`, `method`, `params`,
`body`), or `options.body`. The rejection is pre-flight's: `rejected`, the
first attempt, nothing sent, and `onError` runs as `future` says.

## Parameters

### options

[`PreflightOptions`](../type-aliases/PreflightOptions)

### message

`string`

### url

`string`

The redacted URL to report, or `""` when there is none.

### reason

`"invalid-option"` \| `"invalid-url"`

## Returns

### \_tag

> `readonly` **\_tag**: `"Rejected"`

### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError)

### terminalOnError

> `readonly` **terminalOnError**: `boolean`

Whether `future.terminalOnError` is on, so `onError` runs as a hook for
the rejection. `false` when `future` itself is invalid.
