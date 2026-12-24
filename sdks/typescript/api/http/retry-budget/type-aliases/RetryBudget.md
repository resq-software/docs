# Type Alias: RetryBudget

> **RetryBudget** = `Brand`\<[`RetryBudgetFields`](../interfaces/RetryBudgetFields), `"RetryBudget"`\>

Defined in: [packages/http/src/retry-budget.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L104)

A retry budget made by [retryBudget](../functions/retryBudget). Give it as the `retryBudget`
option of every call that should share it, or once as a `makeFetcher`
default. Branded, so an object with the same fields does not type-check as
one; at run time, anything [retryBudget](../functions/retryBudget) did not make fails pre-flight.

- **A retry takes one token.** The budget is asked once the retry decision
  (`retryOn`, `maxRetryAfter` and the deadline check included) says to retry,
  before `onAttemptError`. With less than one token left the retry is vetoed:
  `onAttemptError` sees `willRetry: false`, and the call fails with that
  attempt's own error, noted on the span as
  `resq.http.retry_budget_exhausted`. A budget can only remove retries,
  never add one, and `retryOn` cannot override it.
- **A token comes back when its retry never sends**: when the deadline, the
  signal or an interruption ends the call during the hooks or the wait
  before it or during the retry's own `onAttempt`, or the wait no longer
  fits in the deadline after the hooks. Once the retry's attempt starts its
  send, the token is spent.
- **A call earns `ratio` tokens**, up to `max`, once it has its outcome (and,
  under `future.terminalOnError`, its `onError` has run; always before
  `onSettled`), when it succeeds or fails with an answer the service gave
  properly: a status the built-in retry rule does not retry (a `404`, say),
  or a `2xx` body that was not JSON or did not match the schema. One that ends with a `429` or a `5xx` (under
  `future.strictRetry`, a status in its retry list), with no answer at all,
  refused, at the deadline, by the signal or by an interruption earns
  nothing: those are the failures a struggling service gives, or ones that
  say nothing about it.
