# Interface: AsyncCache\<D\>

Defined in: [memoize-async/memoize-async.types.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L68)

Async cache contract used by the `@memoizeAsync` decorator. Any store exposing
these four promise-returning operations (e.g. a Redis-backed cache) qualifies.

`get` must resolve `null` for an absent key: `memoizeAsync` distinguishes hit
from miss with a single `get` (never a separate `has` + `get`) to stay race-free
against TTL eviction, so a nullish resolution is read as "not cached". A value
that is itself `null`/`undefined` therefore cannot be cached and is recomputed
each call. All operations share one keyspace.

## Example

```ts
const redisCache: AsyncCache<User> = {
  set: async (key, value) => await redis.set(key, JSON.stringify(value)),
  get: async (key) => {
    const data = await redis.get(key);
    return data ? JSON.parse(data) : null;
  },
  delete: async (key) => await redis.del(key),
  has: async (key) => (await redis.exists(key)) > 0,
};
```

## Type Parameters

### D

`D`

The type of values stored in the cache.

## Properties

### delete

> **delete**: (`key`) =&gt; `Promise`\<`void`\>

Defined in: [memoize-async/memoize-async.types.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L74)

Remove the entry for `key`; resolves regardless of prior presence.

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`void`\>

***

### get

> **get**: (`key`) =&gt; `Promise`\<`D` \| `null`\>

Defined in: [memoize-async/memoize-async.types.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L72)

Retrieve the value for `key`, resolving `null` when the key is absent.

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`D` \| `null`\>

***

### has

> **has**: (`key`) =&gt; `Promise`\<`boolean`\>

Defined in: [memoize-async/memoize-async.types.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L76)

Whether an entry exists for `key`. Not used on the `memoizeAsync` hot path.

#### Parameters

##### key

`string`

#### Returns

`Promise`\<`boolean`\>

***

### set

> **set**: (`key`, `value`) =&gt; `Promise`\<`void`\>

Defined in: [memoize-async/memoize-async.types.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.types.ts#L70)

Store a value for `key`, overwriting any existing entry.

#### Parameters

##### key

`string`

##### value

`D`

#### Returns

`Promise`\<`void`\>
