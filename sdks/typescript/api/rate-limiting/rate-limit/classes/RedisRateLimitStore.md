# Class: RedisRateLimitStore

Defined in: [rate-limit.ts:136](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L136)

[IRateLimitStore](../interfaces/IRateLimitStore) backed by Upstash Redis using the
`@upstash/ratelimit` sliding-window algorithm.

Internally caches one `Ratelimit` instance per `(windowMs,
maxRequests)` pair so re-using the same store across multiple routes
does not allocate a new limiter every call.

Use this for any deployment that runs more than one process — counters
are shared across all nodes via Redis.

## Example

```ts
import { Redis } from "@upstash/redis";
import { RedisRateLimitStore } from "@resq-systems/rate-limiting";

const store = new RedisRateLimitStore(Redis.fromEnv());
const decision = await store.check("user:42", 60_000, 100);
if (!decision.allowed) return new Response("Too many requests", { status: 429 });
```

## Implements

- [`IRateLimitStore`](../interfaces/IRateLimitStore)

## Constructors

### Constructor

> **new RedisRateLimitStore**(`redisClient`, `options?`): `RedisRateLimitStore`

Defined in: [rate-limit.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L149)

#### Parameters

##### redisClient

`Redis`

Connected Upstash Redis client. Reuse the same
  client across stores; do not allocate per request.

##### options?

[`RedisRateLimitStoreOptions`](../interfaces/RedisRateLimitStoreOptions) = `{}`

Optional [RedisRateLimitStoreOptions](../interfaces/RedisRateLimitStoreOptions) controlling
  what `check()` does when Redis does not answer in time.

#### Returns

`RedisRateLimitStore`

## Methods

### check()

> **check**(`key`, `windowMs`, `maxRequests`): `Promise`\<\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}\>

Defined in: [rate-limit.ts:235](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L235)

#### Parameters

##### key

`string`

##### windowMs

`number`

##### maxRequests

`number`

#### Returns

`Promise`\<\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}\>

#### Inherit Doc

**Performs**

a network round-trip to Redis and records the request there;
the counter update is atomic across all processes sharing the client.

**Failure policy.** A Redis *error* (connection refused, auth failure)
is surfaced as a **rejected** `Promise`, never as a decision. A Redis call
that merely does not answer within [RedisRateLimitStoreOptions.timeoutMs](../interfaces/RedisRateLimitStoreOptions#timeoutms)
(default 5000 ms) is governed by [RedisRateLimitStoreOptions.onTimeout](../interfaces/RedisRateLimitStoreOptions#ontimeout):
the default `"allow"` resolves an **admitting** decision with
`{ allowed: true, remaining: 0, limit: 0, resetAt: 0 }` (the same behaviour
`@upstash/ratelimit` has built in), so a surrounding `catch` never sees it;
`"reject"` rejects instead. Detect an admitted timeout by `limit === 0`.

#### Throws

If the Redis call fails, or times out with
  `onTimeout: "reject"`.

#### Implementation of

[`IRateLimitStore`](../interfaces/IRateLimitStore).[`check`](../interfaces/IRateLimitStore#check)

***

### reset()

> **reset**(`key`): `Promise`\<`void`\>

Defined in: [rate-limit.ts:278](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L278)

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`void`\>

#### Inherit Doc

**Deletes**

exactly the window buckets of `key` (`<prefix>:<key>:<bucket>`,
`<bucket>` an integer) for **every** `(windowMs, maxRequests)`
configuration, using `SCAN` + `DEL` on the store's Redis client. Only
integer bucket suffixes are deleted, so resetting `"user:1"` leaves the
counters of `"user:1:child"` (or `"user:1:5"`) untouched. Glob
metacharacters in `key` (`*`, `?`, `[`, `]`, `\`) are escaped, so
`"login:*"` resets only itself. It does not depend on any limiter having
been created, so a fresh process can reset keys that other nodes counted.

Local state: the blocked cache of each limiter is retired and replaced by
a copy without `key`, **before** the Redis delete starts. A `check()` that
began before `reset()` therefore completes into the retired cache and
cannot re-block `key` afterwards (its Redis increment, if it lands after
the delete, is a genuine post-reset request and is counted). Blocked
entries for other keys are preserved.

Resolves once the `SCAN`/`DEL` round-trips have completed. Unlike
[MemoryRateLimitStore.reset](./MemoryRateLimitStore#reset) this does network I/O and **rejects**
if Redis is unreachable (the local caches are still cleared). The scan is
not atomic with concurrent writers: a request counted by another node
while the scan is running may land in a bucket created after the scan.

#### Throws

If the underlying Redis call fails.

#### Implementation of

[`IRateLimitStore`](../interfaces/IRateLimitStore).[`reset`](../interfaces/IRateLimitStore#reset)
