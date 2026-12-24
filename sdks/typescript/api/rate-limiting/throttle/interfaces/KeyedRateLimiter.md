# Interface: KeyedRateLimiter

Defined in: [throttle.ts:657](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L657)

A **per-key** rate limiter: one independent limit per string key (e.g. per
user or IP). The Strategy interface implemented by [SlidingWindowCounter](../classes/SlidingWindowCounter).
Unlike [RateLimiter](./RateLimiter) it is keyed and non-blocking — each [check](#check)
both records the request and returns a [RateLimitDecision](../../decision/type-aliases/RateLimitDecision).

## Methods

### check()

> **check**(`key`): \{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}

Defined in: [throttle.ts:659](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L659)

Record a request for `key` and decide whether it is allowed.

#### Parameters

##### key

`string`

#### Returns

##### Type Literal

\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \}

###### allowed

> `readonly` **allowed**: `true`

Discriminant: the request is permitted.

###### limit

> `readonly` **limit**: `number` = `S.Number`

Configured `maxRequests` for the window (echoed for header generation).

###### remaining

> `readonly` **remaining**: `number` = `S.Number`

Requests remaining in the current window (clamped at `0`).

###### resetAt

> `readonly` **resetAt**: `number` = `S.Number`

Unix epoch ms when the current window resets and counters drop.

***

##### Type Literal

\{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}

###### allowed

> `readonly` **allowed**: `false`

Discriminant: the request is rejected.

###### limit

> `readonly` **limit**: `number` = `S.Number`

Configured `maxRequests` for the window (echoed for header generation).

###### remaining

> `readonly` **remaining**: `0`

Always `0` — a rejected request has nothing left in the window.

###### resetAt

> `readonly` **resetAt**: `number` = `S.Number`

Unix epoch ms when the current window resets and counters drop.

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:663](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L663)

A snapshot of the currently-tracked keys.

#### Returns

`object`

##### activeKeys

> `readonly` **activeKeys**: `number` = `S.Number`

##### keys

> `readonly` **keys**: readonly `string`[]

***

### reset()

> **reset**(`key`): `void`

Defined in: [throttle.ts:661](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L661)

Forget all state for `key`; the next `check(key)` starts fresh.

#### Parameters

##### key

`string`

#### Returns

`void`
