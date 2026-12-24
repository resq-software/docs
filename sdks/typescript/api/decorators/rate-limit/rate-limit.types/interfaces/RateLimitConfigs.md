# Interface: RateLimitConfigs\<T\>

Defined in: [rate-limit/rate-limit.types.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L50)

Configuration for the `@rateLimit` decorator and rateLimitFn.

`timeSpanMs` and `allowedCalls` are required; supply at most one counter — when
both `rateLimitCounter` and `rateLimitAsyncCounter` are set, the async one wins
and the call becomes promise-returning. With no counter, an in-memory
[RateLimitCounter](./RateLimitCounter) is used. With no `keyResolver`, all calls share a single
`"default"` bucket.

## Example

```ts
const config: RateLimitConfigs<ApiService> = {
  timeSpanMs: 60000, // One minute.
  allowedCalls: 100, // 100 calls per minute.
  keyResolver: (userId) => `user-${userId}`,
  exceedHandler: () => {
    throw new Error("Rate limit exceeded");
  },
};
```

## Type Parameters

### T

`T` = `unknown`

The class type a `keyof T` key resolver resolves against.

## Properties

### allowedCalls

> **allowedCalls**: `number`

Defined in: [rate-limit/rate-limit.types.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L54)

Maximum admitted calls per key within the window.

***

### exceedHandler?

> `optional` **exceedHandler?**: () =&gt; `void`

Defined in: [rate-limit/rate-limit.types.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L66)

Invoked (for its side effects) when a call is dropped; a throw here propagates to the caller.

#### Returns

`void`

***

### keyResolver?

> `optional` **keyResolver?**: ((...`args`) =&gt; `string`) \| keyof `T`

Defined in: [rate-limit/rate-limit.types.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L60)

How the rate-limit bucket key is derived. A function is called with the
arguments; a `keyof T` names an instance method invoked with the arguments.
When omitted, all calls share the `"default"` bucket.

***

### rateLimitAsyncCounter?

> `optional` **rateLimitAsyncCounter?**: [`RateLimitAsyncCounter`](./RateLimitAsyncCounter)

Defined in: [rate-limit/rate-limit.types.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L64)

Async counter for distributed limiting; takes precedence over `rateLimitCounter`.

***

### rateLimitCounter?

> `optional` **rateLimitCounter?**: [`RateLimitCounter`](./RateLimitCounter)

Defined in: [rate-limit/rate-limit.types.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L62)

Custom synchronous counter; ignored when `rateLimitAsyncCounter` is set.

***

### timeSpanMs

> **timeSpanMs**: `number`

Defined in: [rate-limit/rate-limit.types.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L52)

Rolling window length in milliseconds; each admitted call is charged for this long.
