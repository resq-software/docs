# retry

## Classes

- [OriginRefusal](./classes/OriginRefusal)
- [RetryOnThrew](./classes/RetryOnThrew)

## Interfaces

- [AbortWatch](./interfaces/AbortWatch)
- [CallProgress](./interfaces/CallProgress)
- [RetryHooks](./interfaces/RetryHooks)
- [RetryPolicy](./interfaces/RetryPolicy)
- [RunState](./interfaces/RunState)

## Type Aliases

- [AttemptFailure](./type-aliases/AttemptFailure)

## Variables

- [DEFAULT\_MAX\_RETRY\_AFTER\_MS](./variables/DEFAULT_MAX_RETRY_AFTER_MS)
- [DEFAULT\_RETRY\_STATUSES](./variables/DEFAULT_RETRY_STATUSES)

## Functions

- [decideRetry](./functions/decideRetry)
- [failureEarns](./functions/failureEarns)
- [parseRetryAfterMs](./functions/parseRetryAfterMs)
- [runWithRetries](./functions/runWithRetries)
- [statusEarns](./functions/statusEarns)
- [withinCall](./functions/withinCall)
