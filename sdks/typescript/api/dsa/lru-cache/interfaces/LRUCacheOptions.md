# Interface: LRUCacheOptions\<K, V\>

Defined in: [lru-cache.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/lru-cache.ts#L42)

Configuration for [LRUCache](../classes/LRUCache).

## Type Parameters

### K

`K` = `unknown`

### V

`V` = `unknown`

## Properties

### defaultTTL?

> `optional` **defaultTTL?**: `number`

Defined in: [lru-cache.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/lru-cache.ts#L53)

Default time-to-live in milliseconds for entries inserted without a
per-call TTL. Omit for entries that never expire by time. Expired
entries are evicted **lazily** on the next `get`/`has` access.

***

### maxSize

> **maxSize**: `number`

Defined in: [lru-cache.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/lru-cache.ts#L47)

Maximum number of entries the cache will hold. Once exceeded, the
least-recently-used entry is evicted.

***

### onEvict?

> `optional` **onEvict?**: (`key`, `value`) =&gt; `void`

Defined in: [lru-cache.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/lru-cache.ts#L61)

Optional callback invoked whenever an entry is evicted to make room
for a new one. Receives the key and value of the evicted entry.

Not called on explicit `delete()` or `clear()`, and not called when
an entry is removed because it expired.

#### Parameters

##### key

`K`

##### value

`V`

#### Returns

`void`
