# Class: KeyedDebounce\<T\>

Defined in: [throttle.ts:509](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L509)

Per-key debounce manager — wraps [debounce](../functions/debounce) with a `Map` keyed
by user-supplied identifiers so different keys debounce
independently.

Typical use: per-input search-as-you-type, per-form auto-save,
per-resource validation. Memory is bounded by `maxKeys` (default 10000, must
be a positive integer): the least-recently-used key is evicted when the bound
is exceeded, and **eviction cancels that key's pending call without invoking
it** (it is dropped, not flushed). With more than `maxKeys` distinct keys
pending at once, the earliest keys' calls never run. Call [cancel](#cancel),
[flush](#flush), or [cancelAll](#cancelall) to release resources explicitly.

## Example

```ts
const search = new KeyedDebounce(runSearch, 300);
search.execute("filter:name", "ali");   // debounced per key
search.execute("filter:tag",  "team");  // independent timer
```

## Type Parameters

### T

`T` *extends* `AnyFunction`

Function being debounced.

## Constructors

### Constructor

> **new KeyedDebounce**\<`T`\>(`func`, `wait`, `options?`): `KeyedDebounce`\<`T`\>

Defined in: [throttle.ts:527](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L527)

#### Parameters

##### func

`T`

Function to debounce. The same instance is used for
  every key.

##### wait

`number`

Quiet window in milliseconds before firing.

##### options?

`object` & `object` = `{}`

Forwarded to [debounce](../functions/debounce) for each key's
  internal debounced wrapper. `maxKeys` (default 10000) bounds the number
  of tracked keys.

#### Returns

`KeyedDebounce`\<`T`\>

#### Throws

If `maxKeys` is not a positive integer.

## Methods

### cancel()

> **cancel**(`key`): `void`

Defined in: [throttle.ts:560](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L560)

Cancel any pending fire for `key` and drop the bucket from the map.
The next `execute(key, …)` will start fresh.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### cancelAll()

> **cancelAll**(): `void`

Defined in: [throttle.ts:581](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L581)

Cancel and drop every bucket.

#### Returns

`void`

***

### execute()

> **execute**(`key`, ...`args`): `void`

Defined in: [throttle.ts:545](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L545)

Push a new call for `key`, lazily creating the debounce bucket on
first invocation. Resets the quiet timer for that key.

#### Parameters

##### key

`string`

##### args

...`Parameters`\<`T`\>

#### Returns

`void`

***

### flush()

> **flush**(`key`): `void`

Defined in: [throttle.ts:573](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L573)

Invoke `key`'s pending call immediately with its latest arguments
(see [debounce](../functions/debounce)'s `flush`); a no-op when nothing is pending. The
bucket stays alive — future `execute(key, …)` calls are still debounced.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:594](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L594)

Snapshot of currently-tracked keys.

#### Returns

`object`

`{ activeKeys, keys }`. The `keys` array is a one-shot
  copy and not kept in sync with future mutations.

##### activeKeys

> `readonly` **activeKeys**: `number` = `S.Number`

##### keys

> `readonly` **keys**: readonly `string`[]
