# Type Alias: RateLimiterStats

> **RateLimiterStats** = *typeof* `RateLimiterStatsSchema.Type`

Defined in: [throttle.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L82)

Capacity snapshot for a keyless limiter, inferred from
[RateLimiterStatsSchema](../variables/RateLimiterStatsSchema).

A read-only, point-in-time copy — not a live view; re-call `getStats()` for
a fresh reading. `availableTokens` is interpreted **per implementation**:
for [TokenBucketLimiter](../classes/TokenBucketLimiter) it is the floored count of withdrawable
tokens, while for [LeakyBucketLimiter](../classes/LeakyBucketLimiter) it is the number of free queue
slots (`capacity − queueSize`). `queueSize` is the count of waiters parked
in [RateLimiter.acquire](../interfaces/RateLimiter#acquire).
