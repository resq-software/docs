# Type Alias: FetcherErrorKind

> **FetcherErrorKind** = `"status"` \| `"timeout"` \| `"deadline"` \| `"transport"` \| `"parse"` \| `"too-large"` \| `"aborted"` \| `"rejected"`

Defined in: [packages/http/src/errors.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L47)

What kind of failure a [FetcherError](../classes/FetcherError) is.

- `status`: a non-2xx response.
- `timeout`: an attempt's `timeout` elapsed (headers, or a body that stalled).
- `deadline`: the call's `deadline` elapsed.
- `transport`: the request or its body did not complete; see `reason`.
- `parse`: a 2xx body arrived and is not valid JSON.
- `rejected`: refused before anything was sent, or at a redirect hop, or,
  under `future.strictRetry`, by the client itself; never retried. See
  `reason`.
- `aborted`: the caller's `signal` fired; never retried. See `abortReason`.
- `too-large`: a `2xx` body went over `maxResponseBytes`; never retried. See
  `limit`, `received` and `source`.

[FetcherValidationError](../classes/FetcherValidationError) reports `validation`.
