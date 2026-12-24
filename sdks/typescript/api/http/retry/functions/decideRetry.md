# Function: decideRetry()

> **decideRetry**(`error`, `retriesDone`, `policy`, `now`, `deadlineAt`, `sample?`): `RetryDecision`

Defined in: [packages/http/src/retry.ts:501](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L501)

**`Internal`**

Decides whether to retry after a failure. Exponential backoff doubles from
`retryDelay` per retry, capped at `maxRetryDelay` and, under `retryJitter:
"full"`, scaled by a random share; a server `Retry-After` raises the wait to
at least that long and is never capped or jittered. Following the `got`
model, a `Retry-After` above `maxRetryAfter` is not waited out: retrying
stops and the real HTTP error is surfaced.

## Parameters

### error

[`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

The failure of the attempt that just ended.

### retriesDone

`number`

Retries already performed (0 after the first attempt).

### policy

[`RetryPolicy`](../interfaces/RetryPolicy)

### now

`number`

Current clock time in milliseconds.

### deadlineAt

`number` \| `undefined`

Absolute deadline in clock milliseconds, when one is set.

### sample?

() =&gt; `number`

Draws the jitter share in `[0, 1)`. Called at most once, and
  only when a wait is computed under full jitter.

## Returns

`RetryDecision`

## Throws

A [RetryOnThrew](../classes/RetryOnThrew) holding whatever [FetcherOptions.retryOn](../../types/interfaces/FetcherOptions#retryon)
  throws, so the run can tell it from a throw of its own or of `sample`.
