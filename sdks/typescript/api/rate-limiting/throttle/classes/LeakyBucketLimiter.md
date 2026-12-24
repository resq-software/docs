# Class: LeakyBucketLimiter

Defined in: [throttle.ts:879](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L879)

Leaky-bucket rate limiter.

Requests are appended to a fixed-capacity FIFO queue and "leak" out
at a constant rate (`requestsPerSecond`). The result is **smoothed**
traffic: even if `acquire` is called in a burst, each protected
action fires at fixed `1000 / requestsPerSecond` millisecond
intervals.

Compared to [TokenBucketLimiter](./TokenBucketLimiter), leaky-bucket does not allow
bursts — pick this when downstream systems can't tolerate spiky
load.

## Example

```ts
const limiter = new LeakyBucketLimiter(50, 5); // up to 50 queued, drains 5/sec
await limiter.acquire();
await downstreamCall();
```

## Implements

- [`RateLimiter`](../interfaces/RateLimiter)

## Constructors

### Constructor

> **new LeakyBucketLimiter**(`capacity`, `requestsPerSecond`): `LeakyBucketLimiter`

Defined in: [throttle.ts:898](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L898)

#### Parameters

##### capacity

`PositiveInt`

Maximum queue depth. Calls to [acquire](#acquire)
  that exceed this throw immediately ("Rate limit exceeded:
  queue full"); use [tryAcquire](#tryacquire) to test first. Construct with
  `toPositiveInt(...)` so invalid depths are rejected at the boundary.

##### requestsPerSecond

`PositiveNumber`

Steady-state drain rate. Internally
  converted to a per-request gap of `1000 / requestsPerSecond`
  milliseconds. May be fractional (e.g. `0.5` = one request every two
  seconds); construct with `toPositiveNumber(...)`.

#### Returns

`LeakyBucketLimiter`

## Methods

### acquire()

> **acquire**(): `Promise`\<`void`\>

Defined in: [throttle.ts:922](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L922)

Enqueue and await release.

Releases are spaced at least `1000 / requestsPerSecond` ms apart: a call
that arrives while the previous release is still inside that interval
waits in the queue for its slot; only a call arriving after a full
interval is released immediately.

Because it is `async`, the overflow failure surfaces as a **rejected**
`Promise` (await/`.catch`), not a synchronous throw. Not cancellable:
no `AbortSignal` hook, and a waiter that made it into the queue resolves
on its scheduled leak — or never, if [reset](#reset) runs first (see
[reset](#reset)). Reads the wall clock and keeps at most one `setTimeout`
armed between leaks.

#### Returns

`Promise`\<`void`\>

#### Throws

With message `"Rate limit exceeded: queue full"` when
  the queue is already at `capacity`. Catch and translate to a 429 in
  HTTP middleware.

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`acquire`](../interfaces/RateLimiter#acquire)

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:985](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L985)

Snapshot of bucket state.

#### Returns

`object`

`{ availableTokens, queueSize, capacity }` where
  `availableTokens = capacity − queueSize` (free queue slots).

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

Defined in: [throttle.ts:1002](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L1002)

Drop every queued waiter and stop processing. The spacing since the
last release is kept, so a release right after `reset()` still honours
the leak interval.

Note: pending promises returned by [acquire](#acquire) will **never
resolve** after a `reset()`. Plumb an `AbortSignal` through call
sites if cancellable waits are required.

#### Returns

`void`

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`reset`](../interfaces/RateLimiter#reset)

***

### tryAcquire()

> **tryAcquire**(): `boolean`

Defined in: [throttle.ts:943](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L943)

Non-blocking probe.

#### Returns

`boolean`

`true` only when the queue is empty **and** a full leak
  interval has passed since the last release — i.e. the caller could
  fire immediately. Returns `false` even when there is room in the
  queue but a previous release is still inside its interval; in that
  case [acquire](#acquire) would still succeed but with a wait. The probe
  does not consume a slot.

#### Implementation of

[`RateLimiter`](../interfaces/RateLimiter).[`tryAcquire`](../interfaces/RateLimiter#tryacquire)
