# Class: MultiMap\<K, V\>

Defined in: [multi-map.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L53)

A map that associates each key with an **ordered list of values** rather than
a single value. Setting the same key repeatedly appends instead of
overwriting, and iteration yields `[key, values]` entries.

Zero-dependency; backed by a native `Map<K, V[]>`, so key equality follows
`SameValueZero` semantics.

## Example

```ts
const byZone = new MultiMap<string, string>();
byZone.set("north", "drone-1");
byZone.set("north", "drone-2");
byZone.get("north"); // → ["drone-1", "drone-2"]
byZone.hasValue("north", "drone-2"); // → true
```

## Type Parameters

### K

`K`

The key type.

### V

`V`

The value type.

## Constructors

### Constructor

> **new MultiMap**\<`K`, `V`\>(): `MultiMap`\<`K`, `V`\>

#### Returns

`MultiMap`\<`K`, `V`\>

## Accessors

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [multi-map.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L108)

The number of distinct keys.

##### Returns

`number`

## Methods

### \[iterator\]()

> **\[iterator\]**(): `IterableIterator`\<\[`K`, `V`[]\]\>

Defined in: [multi-map.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L113)

Iterate `[key, values]` entries, one per distinct key.

#### Returns

`IterableIterator`\<\[`K`, `V`[]\]\>

***

### clear()

> **clear**(): `void`

Defined in: [multi-map.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L132)

Remove all keys and values.

#### Returns

`void`

***

### delete()

> **delete**(`key`, `value`): `void`

Defined in: [multi-map.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L82)

Remove every occurrence of `value` from `key`'s list, keeping the remaining
values. Values are compared with SameValueZero (like [hasValue](#hasvalue)), so
`NaN` can be removed. The key itself is dropped once its list becomes empty, so
[has](#has) reports `false` afterwards (no lingering empty lists).

#### Parameters

##### key

`K`

##### value

`V`

#### Returns

`void`

***

### deleteAll()

> **deleteAll**(`key`): `void`

Defined in: [multi-map.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L98)

Remove `key` and every value stored under it.

#### Parameters

##### key

`K`

#### Returns

`void`

***

### get()

> **get**(`key`): `V`[]

Defined in: [multi-map.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L67)

#### Parameters

##### key

`K`

#### Returns

`V`[]

The values stored under `key`, or an empty array if none.

***

### has()

> **has**(`key`): `boolean`

Defined in: [multi-map.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L72)

#### Parameters

##### key

`K`

#### Returns

`boolean`

`true` if `key` has at least one value.

***

### hasValue()

> **hasValue**(`key`, `value`): `boolean`

Defined in: [multi-map.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L103)

#### Parameters

##### key

`K`

##### value

`V`

#### Returns

`boolean`

`true` if `value` is stored under `key`.

***

### keys()

> **keys**(): `IterableIterator`\<`K`\>

Defined in: [multi-map.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L118)

#### Returns

`IterableIterator`\<`K`\>

An iterator over the distinct keys.

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [multi-map.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L57)

Append `value` to the list stored under `key`.

#### Parameters

##### key

`K`

##### value

`V`

#### Returns

`void`

***

### values()

> **values**(): `V`[]

Defined in: [multi-map.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/multi-map.ts#L123)

#### Returns

`V`[]

A flat list of every value across all keys, in key-insertion order.
