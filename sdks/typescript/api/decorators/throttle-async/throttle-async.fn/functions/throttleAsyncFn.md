# Function: throttleAsyncFn()

> **throttleAsyncFn**\<`D`, `A`\>(`originalMethod`, `parallelCalls?`): [`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

Defined in: [throttle-async/throttle-async.fn.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/throttle-async/throttle-async.fn.ts#L68)

Wrap an async method to limit concurrent executions (function form of
throttleAsync). Calls beyond the limit queue and run in FIFO order.

Each call to `throttleAsyncFn` owns its own [ThrottleAsyncExecutor](../../throttle-async-executor/classes/ThrottleAsyncExecutor) and
queue. The queue is unbounded; a rejected call frees its slot so later calls
still run. There is no cancellation. `parallelCalls` must be a positive integer
(or `Infinity` for no limit); anything else (`0`, negatives, fractions, `NaN`)
throws a `RangeError` immediately instead of queuing every call forever.

## Type Parameters

### D

`D` = `unknown`

The resolved type of the async method.

### A

`A` *extends* `unknown`[] = `unknown`[]

The argument tuple of the original method.

## Parameters

### originalMethod

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The async method to throttle.

### parallelCalls?

`number` = `1`

Maximum number of concurrent calls; defaults to `1`. Must
be a positive integer or `Infinity`.

## Returns

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`, `A`\>

The throttled async method; each returned promise settles with its own
call's result or rejection.

## Throws

When `parallelCalls` is not a positive integer.

## Example

```ts
class ApiClient {
  async fetchUser(userId: string): Promise<User> {
    return fetch(`/api/users/${userId}`).then((r) => r.json());
  }
}

const client = new ApiClient();

// Limit to two concurrent requests.
const throttledFetch = throttleAsyncFn(client.fetchUser.bind(client), 2);

// Execute multiple calls; only two run concurrently.
const users = await Promise.all([
  throttledFetch("1"), // Starts immediately.
  throttledFetch("2"), // Starts immediately.
  throttledFetch("3"), // Queued; starts when 1 or 2 completes.
  throttledFetch("4"), // Queued; starts when a slot frees up.
]);
```
