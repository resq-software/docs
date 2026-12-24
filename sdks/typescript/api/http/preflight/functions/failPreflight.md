# Function: failPreflight()

> **failPreflight**(`error`, `onError?`, `asHook?`): `Effect`\<`never`, [`FetcherError`](../../errors/classes/FetcherError)\>

Defined in: [packages/http/src/preflight.ts:500](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L500)

**`Internal`**

Fails with `error` after notifying `onError` (if any). Used for failures that
occur before the retry pipeline exists (invalid URL, host filters, request
body encoding) so they reach `onError` exactly once, like every other final
failure.

The notification is suspended so it happens when the returned effect runs,
once per run, never when `fetcher()` builds the effect. A throwing `onError`
therefore surfaces from the running effect (as a defect, like the other
`onError` call sites) instead of escaping `fetcher()` synchronously.

Under `future.terminalOnError` (`asHook` given), `onError` runs as a hook
instead: what it returns is waited for, without a bound (no deadline or
signal has started yet), and a failure of it is dropped, recorded on the
current span only when `asHook.record` says the call has a span of its own.
One that is not a function (pre-flight refuses that under the flag) is
skipped rather than called.

## Parameters

### error

[`FetcherError`](../../errors/classes/FetcherError)

### onError?

(`error`) =&gt; `void`

### asHook?

#### record

`boolean`

## Returns

`Effect`\<`never`, [`FetcherError`](../../errors/classes/FetcherError)\>
