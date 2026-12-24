# Function: memoizeAsyncFn()

## Call Signature

> **memoizeAsyncFn**\<`D`, `A`\>(`originalMethod`): [`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

Defined in: [memoize-async/memoize-async.fn.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.fn.ts#L132)

Wrap a promise-returning method so results are cached and concurrent calls are
deduplicated (function form of memoizeAsync).

While a call is in flight, further calls with the same key share its promise;
the resolved value is then cached for later lookups. The second argument omits
to cache forever, is a number for a TTL in milliseconds, or an
[AsyncMemoizeConfig](../../memoize-async.types/interfaces/AsyncMemoizeConfig) for a custom cache, key resolver, and/or expiry.

Concurrency and failure contract:
- Concurrent same-key calls resolve or reject together — they share one
  in-flight promise, which is cleared once it settles (success or failure), so
  a rejection is not cached and the next call re-runs the method.
- A resolved value of `null`/`undefined` is treated as a miss on the next read
  (the cache lookup gates on `!= null`), so such results are recomputed rather
  than served from cache.
- An `expirationTimeMs` of 0 or less caches nothing: the cache is neither read
  nor written, and concurrent calls still share one computation.
- With `expirationTimeMs`, a cached entry is served only while the write that
  stored it is younger than the TTL, counted from just before its `set` was
  issued. This holds even when the cache misbehaves: a `delete` that fails or
  never lands, a `set` that rejects but reaches the store within 30 s (even on
  top of a newer write), a slow `get` that overlaps an eviction, or an eviction
  timer that runs late. A refused entry is treated as a miss and recomputed.
- Each write is evicted one TTL after its `set` settles (a clock/timer effect),
  whether the `set` resolved or rejected. A failed `delete` (rejected, thrown, or
  still unsettled after 10 s) is retried with jittered exponential backoff (250 ms
  doubling to 30 s, 20 attempts) and reported on the first failure, every tenth,
  and when given up; a given-up entry stays refused until its key is written
  again. Retries and second sweeps don't keep the process alive. A write whose
  `set` rejected gets a second sweep 30 s after its eviction, in case it lands
  late. For 30 s after the rejection, a newer write of the key is served no longer
  than the rejected one would have been, so a rejection can leave the key uncached
  for up to 30 s plus the time its `set` took, minus the TTL (longer while
  rejections keep coming); once the second sweep has run, the key is refused while
  it has no write on record. Only a rejected
  `set` that lands more than 30 s after its rejection, on top of a newer write,
  can be served past its TTL, until the newer write's deadline. A new write of a
  key waits (up to 10 s) for a `delete` of that key still in flight, so that
  delete cannot remove the newer entry, and a stale timer never removes it
  either. A `delete` that reported failure (or timed out) but still
  reaches the store later can remove a newer entry early: the cache interface
  cannot tell, and the cost is one recompute, never a stale value. A `delete`
  that throws synchronously is reported and retried too, and the TTL eviction's
  first attempt also rethrows it; the scheduler still evicts every other due
  entry first.
- These rules are model-checked: see `quint/memoize-async.md` in this package,
  which also states what they do not cover. Expiry state lives in this process:
  another process, or this one after a restart, can still read an entry the
  store kept.
- Each memoizer must own its keys in the store. An entry another memoizer,
  process or client wrote under the same key is served without an expiry record,
  and this memoizer's evictions (retries and second sweeps included) can remove
  it, costing that writer a recompute.
- An eviction failure is reported with `console.error`. The message never
  includes the key, but the cache's own error is passed along as it is, so a
  cache that puts keys in its errors has them logged.
- Cancellation is not supported (no `AbortSignal`); failure is always a
  rejected promise, never a resolved error-shaped value.

### Type Parameters

#### D

`D` = `unknown`

The resolved type of the async method.

#### A

`A` *extends* `unknown`[] = `unknown`[]

The argument tuple of the original method.

### Parameters

#### originalMethod

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The async method whose results are cached.

### Returns

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The memoized async method; rejects with whatever `originalMethod`
rejects with, and additionally with a `TypeError` when no `keyResolver` is set
and the arguments are circular (the default key uses `JSON.stringify`).

### Throws

When the TTL is `NaN` or infinite.

### Example

```ts
class ApiClient {
  async fetchData(endpoint: string): Promise<Data> {
    const response = await fetch(endpoint);
    return response.json();
  }
}

const client = new ApiClient();

// Basic memoization.
const memoized = memoizeAsyncFn(client.fetchData.bind(client));

// Concurrent calls share the same promise.
const promise1 = memoized("/api/data");
const promise2 = memoized("/api/data");
const [data1, data2] = await Promise.all([promise1, promise2]);

// With a TTL of 60 seconds.
const withTTL = memoizeAsyncFn(client.fetchData.bind(client), 60000);

// With a custom config.
const withConfig = memoizeAsyncFn(client.fetchData.bind(client), {
  cache: new Map(),
  keyResolver: (endpoint) => endpoint,
  expirationTimeMs: 300000,
});
```

## Call Signature

> **memoizeAsyncFn**\<`T`, `D`, `A`\>(`originalMethod`, `config`): [`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

Defined in: [memoize-async/memoize-async.fn.ts:135](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.fn.ts#L135)

Wrap a promise-returning method so results are cached and concurrent calls are
deduplicated (function form of memoizeAsync).

While a call is in flight, further calls with the same key share its promise;
the resolved value is then cached for later lookups. The second argument omits
to cache forever, is a number for a TTL in milliseconds, or an
[AsyncMemoizeConfig](../../memoize-async.types/interfaces/AsyncMemoizeConfig) for a custom cache, key resolver, and/or expiry.

Concurrency and failure contract:
- Concurrent same-key calls resolve or reject together — they share one
  in-flight promise, which is cleared once it settles (success or failure), so
  a rejection is not cached and the next call re-runs the method.
- A resolved value of `null`/`undefined` is treated as a miss on the next read
  (the cache lookup gates on `!= null`), so such results are recomputed rather
  than served from cache.
- An `expirationTimeMs` of 0 or less caches nothing: the cache is neither read
  nor written, and concurrent calls still share one computation.
- With `expirationTimeMs`, a cached entry is served only while the write that
  stored it is younger than the TTL, counted from just before its `set` was
  issued. This holds even when the cache misbehaves: a `delete` that fails or
  never lands, a `set` that rejects but reaches the store within 30 s (even on
  top of a newer write), a slow `get` that overlaps an eviction, or an eviction
  timer that runs late. A refused entry is treated as a miss and recomputed.
- Each write is evicted one TTL after its `set` settles (a clock/timer effect),
  whether the `set` resolved or rejected. A failed `delete` (rejected, thrown, or
  still unsettled after 10 s) is retried with jittered exponential backoff (250 ms
  doubling to 30 s, 20 attempts) and reported on the first failure, every tenth,
  and when given up; a given-up entry stays refused until its key is written
  again. Retries and second sweeps don't keep the process alive. A write whose
  `set` rejected gets a second sweep 30 s after its eviction, in case it lands
  late. For 30 s after the rejection, a newer write of the key is served no longer
  than the rejected one would have been, so a rejection can leave the key uncached
  for up to 30 s plus the time its `set` took, minus the TTL (longer while
  rejections keep coming); once the second sweep has run, the key is refused while
  it has no write on record. Only a rejected
  `set` that lands more than 30 s after its rejection, on top of a newer write,
  can be served past its TTL, until the newer write's deadline. A new write of a
  key waits (up to 10 s) for a `delete` of that key still in flight, so that
  delete cannot remove the newer entry, and a stale timer never removes it
  either. A `delete` that reported failure (or timed out) but still
  reaches the store later can remove a newer entry early: the cache interface
  cannot tell, and the cost is one recompute, never a stale value. A `delete`
  that throws synchronously is reported and retried too, and the TTL eviction's
  first attempt also rethrows it; the scheduler still evicts every other due
  entry first.
- These rules are model-checked: see `quint/memoize-async.md` in this package,
  which also states what they do not cover. Expiry state lives in this process:
  another process, or this one after a restart, can still read an entry the
  store kept.
- Each memoizer must own its keys in the store. An entry another memoizer,
  process or client wrote under the same key is served without an expiry record,
  and this memoizer's evictions (retries and second sweeps included) can remove
  it, costing that writer a recompute.
- An eviction failure is reported with `console.error`. The message never
  includes the key, but the cache's own error is passed along as it is, so a
  cache that puts keys in its errors has them logged.
- Cancellation is not supported (no `AbortSignal`); failure is always a
  rejected promise, never a resolved error-shaped value.

### Type Parameters

#### T

`T` = `unknown`

The class type a `keyof T` key resolver resolves against.

#### D

`D` = `unknown`

The resolved type of the async method.

#### A

`A` *extends* `unknown`[] = `unknown`[]

The argument tuple of the original method.

### Parameters

#### originalMethod

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The async method whose results are cached.

#### config

[`AsyncMemoizeConfig`](../../memoize-async.types/interfaces/AsyncMemoizeConfig)\<`T`, `D`\>

### Returns

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The memoized async method; rejects with whatever `originalMethod`
rejects with, and additionally with a `TypeError` when no `keyResolver` is set
and the arguments are circular (the default key uses `JSON.stringify`).

### Throws

When the TTL is `NaN` or infinite.

### Example

```ts
class ApiClient {
  async fetchData(endpoint: string): Promise<Data> {
    const response = await fetch(endpoint);
    return response.json();
  }
}

const client = new ApiClient();

// Basic memoization.
const memoized = memoizeAsyncFn(client.fetchData.bind(client));

// Concurrent calls share the same promise.
const promise1 = memoized("/api/data");
const promise2 = memoized("/api/data");
const [data1, data2] = await Promise.all([promise1, promise2]);

// With a TTL of 60 seconds.
const withTTL = memoizeAsyncFn(client.fetchData.bind(client), 60000);

// With a custom config.
const withConfig = memoizeAsyncFn(client.fetchData.bind(client), {
  cache: new Map(),
  keyResolver: (endpoint) => endpoint,
  expirationTimeMs: 300000,
});
```

## Call Signature

> **memoizeAsyncFn**\<`D`, `A`\>(`originalMethod`, `expirationTimeMs`): [`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

Defined in: [memoize-async/memoize-async.fn.ts:139](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/memoize-async.fn.ts#L139)

Wrap a promise-returning method so results are cached and concurrent calls are
deduplicated (function form of memoizeAsync).

While a call is in flight, further calls with the same key share its promise;
the resolved value is then cached for later lookups. The second argument omits
to cache forever, is a number for a TTL in milliseconds, or an
[AsyncMemoizeConfig](../../memoize-async.types/interfaces/AsyncMemoizeConfig) for a custom cache, key resolver, and/or expiry.

Concurrency and failure contract:
- Concurrent same-key calls resolve or reject together — they share one
  in-flight promise, which is cleared once it settles (success or failure), so
  a rejection is not cached and the next call re-runs the method.
- A resolved value of `null`/`undefined` is treated as a miss on the next read
  (the cache lookup gates on `!= null`), so such results are recomputed rather
  than served from cache.
- An `expirationTimeMs` of 0 or less caches nothing: the cache is neither read
  nor written, and concurrent calls still share one computation.
- With `expirationTimeMs`, a cached entry is served only while the write that
  stored it is younger than the TTL, counted from just before its `set` was
  issued. This holds even when the cache misbehaves: a `delete` that fails or
  never lands, a `set` that rejects but reaches the store within 30 s (even on
  top of a newer write), a slow `get` that overlaps an eviction, or an eviction
  timer that runs late. A refused entry is treated as a miss and recomputed.
- Each write is evicted one TTL after its `set` settles (a clock/timer effect),
  whether the `set` resolved or rejected. A failed `delete` (rejected, thrown, or
  still unsettled after 10 s) is retried with jittered exponential backoff (250 ms
  doubling to 30 s, 20 attempts) and reported on the first failure, every tenth,
  and when given up; a given-up entry stays refused until its key is written
  again. Retries and second sweeps don't keep the process alive. A write whose
  `set` rejected gets a second sweep 30 s after its eviction, in case it lands
  late. For 30 s after the rejection, a newer write of the key is served no longer
  than the rejected one would have been, so a rejection can leave the key uncached
  for up to 30 s plus the time its `set` took, minus the TTL (longer while
  rejections keep coming); once the second sweep has run, the key is refused while
  it has no write on record. Only a rejected
  `set` that lands more than 30 s after its rejection, on top of a newer write,
  can be served past its TTL, until the newer write's deadline. A new write of a
  key waits (up to 10 s) for a `delete` of that key still in flight, so that
  delete cannot remove the newer entry, and a stale timer never removes it
  either. A `delete` that reported failure (or timed out) but still
  reaches the store later can remove a newer entry early: the cache interface
  cannot tell, and the cost is one recompute, never a stale value. A `delete`
  that throws synchronously is reported and retried too, and the TTL eviction's
  first attempt also rethrows it; the scheduler still evicts every other due
  entry first.
- These rules are model-checked: see `quint/memoize-async.md` in this package,
  which also states what they do not cover. Expiry state lives in this process:
  another process, or this one after a restart, can still read an entry the
  store kept.
- Each memoizer must own its keys in the store. An entry another memoizer,
  process or client wrote under the same key is served without an expiry record,
  and this memoizer's evictions (retries and second sweeps included) can remove
  it, costing that writer a recompute.
- An eviction failure is reported with `console.error`. The message never
  includes the key, but the cache's own error is passed along as it is, so a
  cache that puts keys in its errors has them logged.
- Cancellation is not supported (no `AbortSignal`); failure is always a
  rejected promise, never a resolved error-shaped value.

### Type Parameters

#### D

`D` = `unknown`

The resolved type of the async method.

#### A

`A` *extends* `unknown`[] = `unknown`[]

The argument tuple of the original method.

### Parameters

#### originalMethod

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The async method whose results are cached.

#### expirationTimeMs

`number`

### Returns

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The memoized async method; rejects with whatever `originalMethod`
rejects with, and additionally with a `TypeError` when no `keyResolver` is set
and the arguments are circular (the default key uses `JSON.stringify`).

### Throws

When the TTL is `NaN` or infinite.

### Example

```ts
class ApiClient {
  async fetchData(endpoint: string): Promise<Data> {
    const response = await fetch(endpoint);
    return response.json();
  }
}

const client = new ApiClient();

// Basic memoization.
const memoized = memoizeAsyncFn(client.fetchData.bind(client));

// Concurrent calls share the same promise.
const promise1 = memoized("/api/data");
const promise2 = memoized("/api/data");
const [data1, data2] = await Promise.all([promise1, promise2]);

// With a TTL of 60 seconds.
const withTTL = memoizeAsyncFn(client.fetchData.bind(client), 60000);

// With a custom config.
const withConfig = memoizeAsyncFn(client.fetchData.bind(client), {
  cache: new Map(),
  keyResolver: (endpoint) => endpoint,
  expirationTimeMs: 300000,
});
```
