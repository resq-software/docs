# Function: memoizeAsyncWithPolicy()

> **memoizeAsyncWithPolicy**\<`T`, `D`, `A`\>(`originalMethod`, `input`, `policy`): [`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

Defined in: [memoize-async/memoize-async.fn.ts:161](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.fn.ts#L161)

[memoizeAsyncFn](./memoizeAsyncFn) with an explicit eviction policy. Internal: not exported
from the package; the model replay test uses it to run model-sized timings.

## Type Parameters

### T

`T` = `unknown`

### D

`D` = `unknown`

### A

`A` *extends* `unknown`[] = `unknown`[]

## Parameters

### originalMethod

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The async method whose results are cached.

### input

`number` \| [`AsyncMemoizeConfig`](../../memoize-async.types/interfaces/AsyncMemoizeConfig)\<`T`, `D`\> \| `undefined`

A TTL in milliseconds, an [AsyncMemoizeConfig](../../memoize-async.types/interfaces/AsyncMemoizeConfig), or `undefined`.

### policy

[`EvictionPolicy`](../../expiry-ledger/interfaces/EvictionPolicy)

Retry, sweep and ordering timings for evictions.

## Returns

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The memoized async method.

## Throws

When the TTL is `NaN` or infinite.
