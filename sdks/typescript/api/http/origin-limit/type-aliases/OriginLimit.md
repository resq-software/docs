# Type Alias: OriginLimit

> **OriginLimit** = `Brand`\<[`OriginLimitFields`](../interfaces/OriginLimitFields), `"OriginLimit"`\>

Defined in: [packages/http/src/origin-limit.ts:89](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L89)

A per-origin limit made by [originLimit](../functions/originLimit). Give it as the `originLimit`
option of every call that should share it, or once as a `makeFetcher`
default. Branded, so an object with the same fields does not type-check as
one; at run time, anything [originLimit](../functions/originLimit) did not make fails pre-flight.

- **A permit covers one attempt**: its redirect hops and the body read
  included, so a slow body holds it, and it is released when the attempt
  ends, before the backoff sleep. Within an attempt the permit comes first,
  then `onAttempt`, then the send.
- **Keyed by the first request's origin.** Redirect hops to other origins
  are not limited (the permit for the first origin is held through them).
- **Waiting counts against `deadline`**, not `timeout`, and ends with the
  signal or an interruption like the rest of the call.
- **Bounded waiting.** Past `concurrency + maxQueue` calls holding or waiting
  for a permit to one origin, a call fails at once as `rejected` with reason
  `concurrency-limited`, never retried. That refusal fires only `onError` and
  `onSettled`, with the attempt that was about to start; a retry it refuses
  gives back its `retryBudget` token.
- **Admission comes at the attempt.** A retry takes its permit when its
  attempt starts, after `onAttemptError` (`willRetry: true`) and `onRetry`
  have announced it, so a retry refused, or ended while it waits, was
  announced but never sent; `onSettled`'s `attempts` counts it.
- **`onAttempt` runs under the permit.** A call that hook awaits to the same
  origin through the same limit needs a second permit, and with every permit
  held that way it never gets one: only the deadline, the signal or an
  interruption ends the wait. Give such calls their own limit, or none.
