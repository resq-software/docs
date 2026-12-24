# Class: KeyedThrottle\<T\>

Defined in: [throttle.ts:398](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L398)

Per-key throttle manager — wraps [throttle](../functions/throttle) with a `Map` keyed
by user-supplied identifiers so different keys throttle independently.

Use cases: per-endpoint throttles, per-user click handlers,
per-document save buffers. Memory is bounded by `maxKeys` (default 10000,
must be a positive integer): the least-recently-used key is evicted when the
bound is exceeded, and **eviction cancels that key's pending trailing call and
forgets its throttle window**. The "at most once per interval" guarantee
therefore only holds while a key stays among the most recent `maxKeys` keys; an
evicted key's next call executes immediately. Call [cancel](#cancel) or
[cancelAll](#cancelall) to free resources explicitly.

## Example

```ts
const saveDoc = new KeyedThrottle(saveToServer, 1000);
saveDoc.execute("doc:42", payload);
saveDoc.execute("doc:43", payload);   // independent timer
```

## Type Parameters

### T

`T` *extends* `AnyFunction`

Function being throttled.

## Constructors

### Constructor

> **new KeyedThrottle**\<`T`\>(`func`, `wait`, `options?`): `KeyedThrottle`\<`T`\>

Defined in: [throttle.ts:416](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L416)

#### Parameters

##### func

`T`

Function to throttle. The same instance is used for
  every key.

##### wait

`number`

Throttle window in milliseconds.

##### options?

`object` & `object` = `{}`

Forwarded to [throttle](../functions/throttle) for each key's
  internal throttled wrapper. `maxKeys` (default 10000) bounds the number
  of tracked keys.

#### Returns

`KeyedThrottle`\<`T`\>

#### Throws

If `maxKeys` is not a positive integer.

## Methods

### cancel()

> **cancel**(`key`): `void`

Defined in: [throttle.ts:453](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L453)

Cancel any pending trailing-edge call for `key` and drop the
bucket from the map. The next `execute(key, …)` will start fresh.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### cancelAll()

> **cancelAll**(): `void`

Defined in: [throttle.ts:462](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L462)

Cancel and drop every bucket.

#### Returns

`void`

***

### execute()

> **execute**(`key`, ...`args`): `ReturnType`\<`T`\> \| `undefined`

Defined in: [throttle.ts:438](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L438)

Invoke `func` under the throttle bucket associated with `key`,
lazily creating that bucket on first call.

#### Parameters

##### key

`string`

##### args

...`Parameters`\<`T`\>

#### Returns

`ReturnType`\<`T`\> \| `undefined`

Whatever the throttled call returns this tick — either
  the freshly-computed result, the cached previous result, or
  `undefined` if neither has fired yet.

***

### getStats()

> **getStats**(): `object`

Defined in: [throttle.ts:475](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L475)

Snapshot of currently-tracked keys.

#### Returns

`object`

`{ activeKeys, keys }`. The `keys` array is a one-shot
  copy and not kept in sync with future mutations.

##### activeKeys

> `readonly` **activeKeys**: `number` = `S.Number`

##### keys

> `readonly` **keys**: readonly `string`[]
