# Class: TokenBucketLimiter

Defined in: [throttle.ts:691](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L691)

Token-bucket rate limiter.

The bucket holds at most `capacity` tokens. Tokens refill **continuously**
over `windowMs` (one full bucket per window — i.e. `capacity / windowMs`
tokens per ms). Each accepted call deducts one token; when no tokens are
available, callers either wait via [acquire](#acquire) or get rejected via
[tryAcquire](#tryacquire).

Token-bucket limiters allow short bursts up to `capacity` while pinning
the long-run average to `capacity / windowMs`. Use this when bursty
traffic is acceptable; pick [LeakyBucketLimiter](./LeakyBucketLimiter) when you need
smoother request spacing.

## Example

```ts
const limiter = new TokenBucketLimiter(5, 60_000); // 5 req/min
await limiter.acquire();
fetch("/api/data");
```

## Implements

- [`RateLimiter`](../interfaces/RateLimiter)

## Constructors

### Constructor

> **new TokenBucketLimiter**(`capacity`, `windowMs`): `TokenBucketLimiter`

Defined in: [throttle.ts:710](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L710)

#### Parameters

##### capacity

`PositiveInt`

Maximum bucket size (also the burst limit). Construct
  with `toPositiveInt(...)` so zero, negative, and fractional capacities
  are rejected at the boundary.

##### windowMs

`PositiveMillis`

Time window over which one full bucket of
  tokens accumulates. The steady-state rate is
  `capacity / windowMs` tokens per millisecond. Construct with
  `toPositiveMillis(...)`.

#### Returns

`TokenBucketLimiter`

## Methods

### acquire()

> **acquire**(): `Promise`\<`void`\>

Defined in: [throttle.ts:750](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L750)

Take one token, awaiting future refills if the bucket is empty.

Calls are released in FIFO order: a call made while others are still
queued waits behind them even if a token happens to be available.
Resolved promises consume one token each — the resolver `await`s and
proceeds with the protected work without further bookkeeping.

Never rejects and is **not cancellable**: there is no `AbortSignal`
hook, so a waiter enqueued while the bucket is empty resolves only
once a token refills — or, if [reset](#reset) runs in the meantime,
**never** (see [reset](#reset)). Reads the wall clock and keeps at most
one `setTimeout` armed while any waiter is queued; every queued waiter
is eventually released, none is dropped.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`acquire`](../interfaces/RateLimiter#acquire)

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:827](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L827)

Snapshot of bucket state.

#### Returns

`object`

`{ availableTokens, queueSize, capacity }` —
  `availableTokens` is rounded down so it never claims more
  tokens than a caller could actually withdraw.

##### availableTokens

> `readonly` **availableTokens**: `number` = `S.Number`

##### capacity

> `readonly` **capacity**: `number` = `S.Number`

##### queueSize

> `readonly` **queueSize**: `number` = `S.Number`

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`getStats`](../interfaces/RateLimiter#getstats)

***

### reset()

> **reset**(): `void`

Defined in: [throttle.ts:844](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L844)

Refill the bucket to capacity and abandon any queued waiters.

Note: queued promises returned by [acquire](#acquire) that were
waiting at the time of `reset()` will **never resolve**. Use
with care in long-running services; prefer plumbing an
`AbortSignal` through call sites instead of resetting.

#### Returns

`void`

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`reset`](../interfaces/RateLimiter#reset)

***

### tryAcquire()

> **tryAcquire**(): `boolean`

Defined in: [throttle.ts:776](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L776)

Non-blocking variant of [acquire](#acquire).

Honors the FIFO queue: while any [acquire](#acquire) caller is waiting it
returns `false` even if a token has just accrued, so a probe can never take
a token ahead of a queued waiter.

#### Returns

`boolean`

`true` if a token was consumed, `false` if the bucket
  was empty or callers are queued (the caller should drop the request,
  return 429, or apply its own back-pressure).

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`tryAcquire`](../interfaces/RateLimiter#tryacquire)
