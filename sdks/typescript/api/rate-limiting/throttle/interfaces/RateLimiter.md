# Interface: RateLimiter

Defined in: [throttle.ts:626](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L626)

A **keyless** rate limiter: one bucket per instance, guarding a single stream
of work. The Strategy interface shared by [TokenBucketLimiter](../classes/TokenBucketLimiter) (bursty)
and [LeakyBucketLimiter](../classes/LeakyBucketLimiter) (smoothed) — depend on this abstraction and swap
the algorithm without touching call sites, provided call sites already honor
the interface contract (handle a rejected [RateLimiter.acquire](#acquire), and do
not assume [RateLimiter.tryAcquire](#tryacquire) reserves a slot). See each method's
doc for where the two algorithms legitimately diverge.

## Example

```ts
async function guarded(limiter: RateLimiter, work: () => Promise<void>) {
  await limiter.acquire();
  await work();
}
// interchangeable:
guarded(new TokenBucketLimiter(toPositiveInt(5), toPositiveMillis(1000)), work);
guarded(new LeakyBucketLimiter(toPositiveInt(5), toPositiveNumber(2)), work);
```

## Methods

### acquire()

> **acquire**(): `Promise`\<`void`\>

Defined in: [throttle.ts:634](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L634)

Take one slot, awaiting future capacity if none is available.

Implementations backed by a bounded queue (e.g. [LeakyBucketLimiter](../classes/LeakyBucketLimiter))
MAY reject once that bound is exceeded rather than waiting indefinitely, so
callers must handle rejection — not only eventual resolution.

#### Returns

`Promise`\<`void`\>

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:646](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L646)

A snapshot of the limiter's current capacity state.

#### Returns

`object`

##### availableTokens

> `readonly` **availableTokens**: `number` = `S.Number`

##### capacity

> `readonly` **capacity**: `number` = `S.Number`

##### queueSize

> `readonly` **queueSize**: `number` = `S.Number`

***

### reset()

> **reset**(): `void`

Defined in: [throttle.ts:648](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L648)

Restore full capacity, abandoning any queued waiters.

#### Returns

`void`

***

### tryAcquire()

> **tryAcquire**(): `boolean`

Defined in: [throttle.ts:644](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L644)

Non-blocking probe for a free slot.

Implementations that can consume atomically (e.g. [TokenBucketLimiter](../classes/TokenBucketLimiter))
reserve a slot when they return `true`. Implementations that cannot guarantee
atomic reservation (e.g. [LeakyBucketLimiter](../classes/LeakyBucketLimiter)) may probe without
reserving — check the concrete class before relying on `true` to mean a
slot is held for you.

#### Returns

`boolean`
