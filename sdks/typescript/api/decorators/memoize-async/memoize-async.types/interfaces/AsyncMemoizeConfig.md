# Interface: AsyncMemoizeConfig\<T, D\>

Defined in: [memoize-async/memoize-async.types.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L94)

Configuration for the `@memoizeAsync` decorator and memoizeAsyncFn. The
cache may be synchronous or asynchronous.

## Example

```ts
const config: AsyncMemoizeConfig<ApiService, User> = {
  cache: redisCache,
  keyResolver: (userId) => `user:${userId}`,
  expirationTimeMs: 300000,
};
```

## Type Parameters

### T

`T`

The class type a `keyof T` key resolver resolves against.

### D

`D`

The resolved type of the async method.

## Properties

### cache?

> `optional` **cache?**: [`Cache`](../../../memoize/memoize.types/interfaces/Cache)\<`D`\> \| [`AsyncCache`](./AsyncCache)\<`D`\>

Defined in: [memoize-async/memoize-async.types.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L99)

Custom cache, synchronous ([Cache](../../../memoize/memoize.types/interfaces/Cache)) or asynchronous ([AsyncCache](./AsyncCache));
when omitted, a fresh `Map` is used.

***

### expirationTimeMs?

> `optional` **expirationTimeMs?**: `number`

Defined in: [memoize-async/memoize-async.types.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L111)

Per-entry time-to-live in milliseconds, measured from insertion. When omitted,
entries never expire.

***

### keyResolver?

> `optional` **keyResolver?**: [`KeyResolver`](../../../memoize/memoize.types/type-aliases/KeyResolver) \| keyof `T`

Defined in: [memoize-async/memoize-async.types.ts:106](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L106)

How cache keys are derived. A [KeyResolver](../../../memoize/memoize.types/type-aliases/KeyResolver) is called with the
arguments; a `keyof T` names an instance method resolved and bound to `this`
at call time. When omitted, the key is a type-aware `JSON.stringify` of the
arguments (`null`, `undefined`, `NaN`, `±Infinity` and bigints stay distinct).
