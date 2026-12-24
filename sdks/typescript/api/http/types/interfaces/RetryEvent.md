# Interface: RetryEvent

Defined in: [packages/http/src/types.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L104)

What [FetcherOptions.onRetry](./FetcherOptions#onretry) receives before the fetcher waits to retry.

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: [packages/http/src/types.ts:106](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L106)

The attempt that failed, counting from `1`.

***

### delayMs

> `readonly` **delayMs**: `number`

Defined in: [packages/http/src/types.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L113)

The wait before the next attempt, in milliseconds: the shaped backoff, or a
longer `Retry-After` (see [FetcherOptions.retryJitter](./FetcherOptions#retryjitter)).

***

### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

Defined in: [packages/http/src/types.ts:115](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L115)

The failure that is retried.

***

### nextAttempt

> `readonly` **nextAttempt**: `number`

Defined in: [packages/http/src/types.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L108)

The attempt that follows the wait: `attempt + 1`.
