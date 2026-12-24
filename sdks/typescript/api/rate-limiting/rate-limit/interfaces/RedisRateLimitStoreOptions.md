# Interface: RedisRateLimitStoreOptions

Defined in: [rate-limit.ts:329](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L329)

Options for [RedisRateLimitStore](../classes/RedisRateLimitStore).

## Properties

### onTimeout?

> `readonly` `optional` **onTimeout?**: [`RedisTimeoutPolicy`](../type-aliases/RedisTimeoutPolicy)

Defined in: [rate-limit.ts:340](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L340)

Outcome of a `check()` that times out: `"allow"` (default, the historical
`@upstash/ratelimit` behaviour) resolves an admitting decision with
`limit: 0`; `"reject"` rejects so the caller's `catch` can fail closed.

***

### timeoutMs?

> `readonly` `optional` **timeoutMs?**: `number`

Defined in: [rate-limit.ts:334](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L334)

Milliseconds `check()` waits for Redis. `0` (or negative) waits for the
Redis client's own timeouts only. Default `5000`.
