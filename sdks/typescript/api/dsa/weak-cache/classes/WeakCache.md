# Class: WeakCache\<K, V\>

Defined in: [weak-cache.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/weak-cache.ts#L47)

A lazy, memoizing micro-cache keyed by objects and backed by a `WeakMap`.

Because storage is a `WeakMap`, an entry is eligible for garbage collection
as soon as its key object has no other references — there is no size bound,
no eviction policy, and no way to enumerate entries. This makes it ideal for
attaching derived data to objects you don't own, without leaking memory when
those objects go away. Keys must be objects (`WeakMap`'s constraint); values
are stored by reference, never copied or frozen.

## Example

```ts
const areas = new WeakCache<{ w: number; h: number }, number>();
const rect = { w: 4, h: 5 };
areas.get(rect, (r) => r.w * r.h); // → 20 (computed)
areas.get(rect, () => -1);         // → 20 (cached; callback not called)
```

## Type Parameters

### K

`K` *extends* `object`

The object key type. Constrained to `object` because `WeakMap`
  keys must be garbage-collectable references, not primitives.

### V

`V`

The cached value type.

## Constructors

### Constructor

> **new WeakCache**\<`K`, `V`\>(): `WeakCache`\<`K`, `V`\>

#### Returns

`WeakCache`\<`K`, `V`\>

## Properties

### items

> `readonly` **items**: `WeakMap`\<`K`, `V`\>

Defined in: [weak-cache.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/weak-cache.ts#L52)

The backing `WeakMap`. Exposed for direct inspection; prefer [get](#get)
for the memoizing read path.

## Methods

### get()

> **get**\<`P`\>(`item`, `cb`): `V`

Defined in: [weak-cache.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/weak-cache.ts#L77)

Return the cached value for `item`, computing and storing it on first miss.

On a miss, `cb` is invoked exactly once and its result is cached; later
calls with the same key return the stored value without calling `cb`
again. Mutates the backing map as a side effect of caching a computed
value.

Re-entrancy: if `cb` itself calls `get` for the *same* key (a recursive
memoizing loader) the inner call runs its own loader and stores its result;
when the outer `cb` returns, the already-stored value is kept and returned
instead of being overwritten, so the cache never changes value once set.
A loader that unconditionally re-enters on the same key recurses without
bound, so guard against that in the loader. If `cb` throws, the failing call does not cache a result of its own, but
values already stored by completed inner (re-entrant) calls remain; there
is no rollback.

#### Type Parameters

##### P

`P` *extends* `object`

The concrete key subtype, preserved so `cb` receives `item`
  at its exact type rather than the widened `K`.

#### Parameters

##### item

`P`

The object key to read (and cache under on a miss).

##### cb

(`item`) =&gt; `V`

Loader invoked only on a miss to compute the value for `item`.

#### Returns

`V`

The cached value, or the value freshly computed by `cb`.
