# Class: SlidingWindowCounter

Defined in: [throttle.ts:1044](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1044)

Sliding-window counter for per-key rate limiting.

Maintains a `current` and `previous` window count per key and
estimates the *weighted* request rate over the trailing
`windowMs` ms by interpolating between the two windows. This
provides smoother enforcement than a fixed-window counter (which
lets twice the limit through across a window boundary) without the
memory cost of a true sliding-window log. Being an approximation, a burst
straddling a window boundary can still admit up to roughly `2 * maxRequests`
within one true `windowMs`; use a strict sliding log if that is unacceptable.

Calls a periodic `cleanup` every `windowMs` ms to drop stale
entries. The timer is `unref()`'d, so it never keeps the process alive on
its own, but it (and the counters map) stays reachable until you call
[SlidingWindowCounter.dispose](#dispose). Call `dispose()` when discarding a
limiter (tests, short-lived workers, per-request instances) to release the
timer; `check()` keeps working afterwards, only the periodic sweep stops.

## Example

```ts
const counter = new SlidingWindowCounter(60_000, 100); // 100 req/min
const decision = counter.check(`user:${userId}`);
if (!decision.allowed) return new Response("Too many requests", { status: 429 });
```

## Implements

- [`KeyedRateLimiter`](../interfaces/KeyedRateLimiter)

## Constructors

### Constructor

> **new SlidingWindowCounter**(`windowMs`, `maxRequests`): `SlidingWindowCounter`

Defined in: [throttle.ts:1057](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1057)

#### Parameters

##### windowMs

`PositiveMillis`

Sliding-window length in milliseconds. Construct with
  `toPositiveMillis(...)` so non-positive windows are rejected at the
  boundary.

##### maxRequests

`PositiveInt`

Maximum allowed weighted count per window
  per key. Construct with `toPositiveInt(...)`.

#### Returns

`SlidingWindowCounter`

## Methods

### check()

> **check**(`key`): \{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}

Defined in: [throttle.ts:1095](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1095)

Atomically increment the counter for `key` and decide whether
to allow the request based on the trailing weighted count.

#### Parameters

##### key

`string`

#### Returns

A [RateLimitDecision](../../decision/type-aliases/RateLimitDecision) — the same discriminated union the
  store layer returns — where:
  - `allowed` — `true` if under the limit; `false` if rejected
    (counter is **not** incremented in this case).
  - `remaining` — best-effort lower bound on how many more
    requests fit in the current window for this key (`0` when rejected).
  - `limit` — the configured `maxRequests` for this counter.
  - `resetAt` — Unix epoch ms when the current fixed window
    boundary rolls over.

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

#### Implementation of

[`KeyedRateLimiter`](../interfaces/KeyedRateLimiter).[`check`](../interfaces/KeyedRateLimiter#check)

***

### dispose()

> **dispose**(): `void`

Defined in: [throttle.ts:1074](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1074)

Stop the periodic cleanup sweep and release its timer. Idempotent. The
limiter remains usable afterwards; stale keys are simply no longer swept
automatically.

#### Returns

`void`

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:1170](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1170)

Snapshot of currently-tracked keys.

#### Returns

`object`

`{ activeKeys, keys }`. The `keys` array is a one-shot
  copy and not kept in sync with future mutations.

##### activeKeys

> `readonly` **activeKeys**: `number` = `S.Number`

##### keys

> `readonly` **keys**: readonly `string`[]

#### Implementation of

[`KeyedRateLimiter`](../interfaces/KeyedRateLimiter).[`getStats`](../interfaces/KeyedRateLimiter#getstats)

***

### reset()

> **reset**(`key`): `void`

Defined in: [throttle.ts:1145](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1145)

Forget all state for `key`. The next `check(key)` starts fresh.

Useful for admin/test reset paths and for clearing limits when
a user upgrades to a higher tier.

#### Parameters

##### key

`string`

#### Returns

`void`

#### Implementation of

[`KeyedRateLimiter`](../interfaces/KeyedRateLimiter).[`reset`](../interfaces/KeyedRateLimiter#reset)
