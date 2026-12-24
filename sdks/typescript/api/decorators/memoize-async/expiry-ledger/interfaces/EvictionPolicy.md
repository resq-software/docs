# Interface: EvictionPolicy

Defined in: [memoize-async/expiry-ledger.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L34)

Timings and bounds for evictions; [DEFAULT\_EVICTION\_POLICY](../variables/DEFAULT_EVICTION_POLICY) in production.

## Properties

### deleteTimeoutMs

> `readonly` **deleteTimeoutMs**: `number`

Defined in: [memoize-async/expiry-ledger.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L47)

How long one async `delete` may stay unsettled before it counts as failed, in ms;
its outcome, if it ever comes, is then ignored. `Infinity` turns the deadline off.

***

### lateWriteSweepMs

> `readonly` **lateWriteSweepMs**: `number`

Defined in: [memoize-async/expiry-ledger.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L52)

How long after the eviction of a write whose `set` failed a second sweep runs, in
ms; also how long after its rejection such a write is taken to be able to land.

***

### maxAbandonedKeys

> `readonly` **maxAbandonedKeys**: `number`

Defined in: [memoize-async/expiry-ledger.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L59)

Most given-up keys whose records are kept. Past it the oldest record is dropped,
and its key goes into the fixed-size filter of refused keys.

***

### maxDeleteAttempts

> `readonly` **maxDeleteAttempts**: `number`

Defined in: [memoize-async/expiry-ledger.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L42)

`delete` attempts per eviction before the eviction is given up.

***

### orderWaitMs

> `readonly` **orderWaitMs**: `number`

Defined in: [memoize-async/expiry-ledger.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L54)

Longest a write waits for the previous eviction's `delete` to settle, in ms.

***

### retryBaseMs

> `readonly` **retryBaseMs**: `number`

Defined in: [memoize-async/expiry-ledger.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L36)

Delay before the first retry of a failed `delete`, in ms; it doubles per attempt.

***

### retryCapMs

> `readonly` **retryCapMs**: `number`

Defined in: [memoize-async/expiry-ledger.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L38)

Longest delay between two retries, in ms.

***

### retryJitter

> `readonly` **retryJitter**: `number`

Defined in: [memoize-async/expiry-ledger.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L40)

Random spread of each retry delay, as a fraction (`0.2` is ±20%).
