# Interface: IRateLimitStore

Defined in: [rate-limit.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L84)

Pluggable backend for rate-limit state.

Implementations decide how counters are stored and how concurrency is
resolved (in-memory, Redis, distributed log, …). Stores are designed
to be reused across multiple `(windowMs, maxRequests)` configurations
keyed by the caller's `key` (typically `userId`, `ip`, or
`route + clientId`).

## Methods

### check()

> **check**(`key`, `windowMs`, `maxRequests`): `Promise`\<\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}\>

Defined in: [rate-limit.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L107)

Atomically increment the counter for `key` within a sliding window
of `windowMs` and decide whether to allow the request.

The window is a sliding-window *counter* (an approximation), not a strict
sliding log: a burst straddling a window boundary can admit up to roughly
`2 * maxRequests` within one true `windowMs`.

This is **not** a pure query: an allowed request is recorded (the
counter is advanced) as a side effect, so calling `check` twice
consumes two slots. Reads the wall clock to place the window.
Distributed implementations reach out to their backend and may
therefore reject; a rejected `Promise` signals an infrastructure
failure, distinct from a resolved `{ allowed: false }` decision.

#### Parameters

##### key

`string`

Caller-chosen identity key (e.g. `"user:42"`).

##### windowMs

`number`

Window length in milliseconds.

##### maxRequests

`number`

Maximum requests permitted in the window.

#### Returns

`Promise`\<\{ `allowed`: `true`; `limit`: `number`; `remaining`: `number`; `resetAt`: `number`; \} \| \{ `allowed`: `false`; `limit`: `number`; `remaining`: `0`; `resetAt`: `number`; \}\>

A [RateLimitDecision](../../decision/type-aliases/RateLimitDecision) describing the decision; a
  rejected `Promise` (implementation-dependent) signals that the
  decision could not be reached, not that the request was denied.

***

### reset()

> **reset**(`key`): `Promise`\<`void`\>

Defined in: [rate-limit.ts:112](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/rate-limit.ts#L112)

Drop any state held for `key`. Useful for admin / unit-test reset
paths; not invoked by middleware itself.

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`void`\>
