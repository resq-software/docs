# Class: Semaphore

Defined in: [packages/helpers/src/utils/semaphore.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/semaphore.ts#L66)

An async counting semaphore that caps how many holders may proceed
concurrently. A caller `await`s [acquire](#acquire) before
entering the guarded section and must call [release](#release)
exactly once when finished — pair them with `try`/`finally`.

Waiters are released in FIFO order.

## Example

```ts
const gate = new Semaphore(2); // at most 2 concurrent fetches
await Promise.all(
  urls.map(async (url) => {
    await gate.acquire();
    try {
      return await fetch(url);
    } finally {
      gate.release();
    }
  }),
);
```

## Constructors

### Constructor

> **new Semaphore**(`max`): `Semaphore`

Defined in: [packages/helpers/src/utils/semaphore.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/semaphore.ts#L79)

#### Parameters

##### max

`number`

Maximum number of holders allowed at once: an integer or
  `Infinity` (unbounded). Integers `<= 0` block every acquirer until
  [setMax](#setmax) raises the limit.

#### Returns

`Semaphore`

#### Throws

If `max` is `NaN`, fractional or `-Infinity` — such a
  limit would either block forever (`NaN`) or admit a surprising number of
  holders (`1.5` admits two).

## Methods

### acquire()

> **acquire**(): `Promise`\<`void`\>

Defined in: [packages/helpers/src/utils/semaphore.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/semaphore.ts#L98)

Acquire a slot; the returned promise resolves once one is available.

#### Returns

`Promise`\<`void`\>

***

### release()

> **release**(): `void`

Defined in: [packages/helpers/src/utils/semaphore.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/semaphore.ts#L117)

Release a previously-acquired slot, letting the next waiter proceed.

Guarded against underflow: a stray release with no matching acquire is
ignored rather than driving the counter negative, which would silently
admit more than `max` concurrent holders. Ignoring (instead of throwing)
keeps `release()` safe to call from a `finally` block.

The semaphore cannot tell holders apart, so a *double* release by a holder
that did acquire frees a slot that belongs to another holder. Call it
exactly once per successful `acquire()`.

#### Returns

`void`

***

### setMax()

> **setMax**(`max`): `void`

Defined in: [packages/helpers/src/utils/semaphore.ts:91](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/semaphore.ts#L91)

Change the maximum concurrency. Raising it flushes any waiters that now
fit; lowering it only takes effect as in-flight holders release.

#### Parameters

##### max

`number`

#### Returns

`void`

#### Throws

If `max` is `NaN`, fractional or `-Infinity`; the
  previous limit is kept.
