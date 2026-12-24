# Class: MemoryRateLimitStore

Defined in: [rate-limit.ts:418](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L418)

[IRateLimitStore](../interfaces/IRateLimitStore) that keeps counters in a process-local `Map`.

Suitable for **single-process** deployments only — a multi-instance
deployment will under-count because each instance sees only its own
traffic. Use [RedisRateLimitStore](./RedisRateLimitStore) (or another distributed
backend) in production when more than one node serves traffic.

**Approximate window.** The limit is a sliding-window *counter*: it weights the
previous window's count by how much of it still overlaps the trailing
`windowMs`, assuming that traffic was spread evenly. A burst at the end of one
window followed by a burst at the start of the next can therefore admit up to
roughly `2 * maxRequests` inside a single true `windowMs` span. Use a true
sliding log (not provided here) when a strict per-span cap is required.

**Eviction forgets counters.** At most `maxSize` keys (default 10000) are
tracked; the least-recently-used key is evicted when the bound is exceeded and
an evicted key starts a fresh window on its next check. Under key churn
beyond `maxSize` (for example an attacker rotating many distinct keys) a
limited key can therefore be admitted again early — the store fails open
rather than growing without bound. Size `maxSize` above the number of
concurrently active keys.

Counters are reset *implicitly* once the window expires — the next
`check()` past `resetAt` starts a fresh window. There is no
background sweeper, so memory grows with the number of distinct keys
over the lifetime of the process; pair with periodic `reset()` for
long-lived processes that see unbounded key cardinality.

## Implements

- [`IRateLimitStore`](../interfaces/IRateLimitStore)

## Constructors

### Constructor

> **new MemoryRateLimitStore**(`options?`): `MemoryRateLimitStore`

Defined in: [rate-limit.ts:429](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L429)

#### Parameters

##### options?

`maxSize` (default 10000) bounds the tracked keys; the
  least-recently-used key is evicted beyond it and restarts with a fresh
  window (fail-open under key churn above `maxSize`).

###### maxSize?

`number`

#### Returns

`MemoryRateLimitStore`

## Methods

### check()

> **check**(`key`, `windowMs`, `maxRequests`): `Promise`\<\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}\>

Defined in: [rate-limit.ts:447](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L447)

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

**Purely**

process-local: reads the wall clock, mutates the backing LRU
entry for `key` in place, and always **resolves** — there is no I/O to
fail on, so it never rejects. The `async` signature exists only to
satisfy [IRateLimitStore](../interfaces/IRateLimitStore). Concurrent calls are safe within a
single JS event loop, but two processes each keep independent counters
(hence the single-process caveat on the class). A key is tracked by one
counter: when it is checked under a different `windowMs` than before, its
current weighted request count is carried over into the new window (it is
never reset), so one key cannot exceed its limit by alternating window
lengths. Use distinct keys to keep configurations fully independent.

#### Implementation of

[`IRateLimitStore`](../interfaces/IRateLimitStore).[`check`](../interfaces/IRateLimitStore#check)

***

### reset()

> **reset**(`key`): `Promise`\<`void`\>

Defined in: [rate-limit.ts:502](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L502)

Drop any state held for `key`. Useful for admin / unit-test reset
paths; not invoked by middleware itself.

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IRateLimitStore`](../interfaces/IRateLimitStore).[`reset`](../interfaces/IRateLimitStore#reset)
