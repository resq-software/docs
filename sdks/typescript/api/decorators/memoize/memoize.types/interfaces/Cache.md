# Interface: Cache\<D\>

Defined in: [memoize/memoize.types.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L67)

Cache contract used by the `@memoize` decorator. Any store with these four
synchronous operations (a plain `Map`, an LRU, etc.) can back the cache.

`has` is the authority on presence, not `get`: a stored value may legitimately
be `null`/`undefined`, so `memoize` calls `has` first and only then `get`. An
implementation must therefore keep the two consistent for the same key. All
four operations share one keyspace and run synchronously (use
AsyncCache for a promise-based store).

## Example

```ts
const cache: Cache<User> = {
  set: (key, value) => storage.set(key, value),
  get: (key) => storage.get(key),
  delete: (key) => storage.delete(key),
  has: (key) => storage.has(key),
};
```

## Type Parameters

### D

`D`

The type of values stored in the cache.

## Properties

### delete

> **delete**: (`key`) =&gt; `void`

Defined in: [memoize/memoize.types.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L76)

Remove the entry for `key`; a no-op when the key is absent.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### get

> **get**: (`key`) =&gt; `D` \| `null` \| `undefined`

Defined in: [memoize/memoize.types.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L74)

Retrieve a value for `key`. A `null`/`undefined` result is ambiguous — it may
be an absent key or a stored nullish value — so callers must gate on `has`.

#### Parameters

##### key

`string`

#### Returns

`D` \| `null` \| `undefined`

***

### has

> **has**: (`key`) =&gt; `boolean`

Defined in: [memoize/memoize.types.ts:78](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L78)

Whether an entry exists for `key`; the authoritative presence check.

#### Parameters

##### key

`string`

#### Returns

`boolean`

***

### set

> **set**: (`key`, `value`) =&gt; `void`

Defined in: [memoize/memoize.types.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L69)

Store a value in the cache, overwriting any existing entry for `key`.

#### Parameters

##### key

`string`

##### value

`D`

#### Returns

`void`
