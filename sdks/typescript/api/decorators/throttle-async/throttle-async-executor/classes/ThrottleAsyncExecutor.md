# Class: ThrottleAsyncExecutor\<D\>

Defined in: [throttle-async/throttle-async-executor.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/throttle-async/throttle-async-executor.ts#L58)

Manages the queue and execution of throttled async calls, ensuring at most a
fixed number run concurrently and queuing the rest until a slot frees up.

Queued calls dispatch in FIFO order; each slot is released once its call settles
(resolve or reject), which drives the next dispatch. `parallelCalls` must be
a positive integer (or `Infinity` for no limit); the constructor throws a
`RangeError` otherwise, since a value below `1` (or `NaN`) could never dispatch
and every queued call would hang.

## Example

```ts
const executor = new ThrottleAsyncExecutor(
  async (data) => await fetchData(data),
  3, // At most three concurrent calls.
);

// Execute multiple calls.
const promises = [
  executor.exec(this, ["arg1"]),
  executor.exec(this, ["arg2"]),
  executor.exec(this, ["arg3"]),
  executor.exec(this, ["arg4"]), // Queued.
  executor.exec(this, ["arg5"]), // Queued.
];

const results = await Promise.all(promises);
```

## Type Parameters

### D

`D`

The resolved type of the async method.

## Constructors

### Constructor

> **new ThrottleAsyncExecutor**\<`D`\>(`fun`, `parallelCalls`): `ThrottleAsyncExecutor`\<`D`\>

Defined in: [throttle-async/throttle-async-executor.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/throttle-async/throttle-async-executor.ts#L73)

Create a new executor.

#### Parameters

##### fun

[`AsyncMethod`](../../../types/type-aliases/AsyncMethod)\<`D`\>

The async method to throttle.

##### parallelCalls

`number`

Maximum number of concurrent calls allowed: a positive
integer, or `Infinity` for no limit.

#### Returns

`ThrottleAsyncExecutor`\<`D`\>

#### Throws

When `parallelCalls` is `NaN`, below `1`, or fractional.

## Methods

### exec()

> **exec**(`context`, `args`): `Promise`\<`D`\>

Defined in: [throttle-async/throttle-async-executor.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/throttle-async/throttle-async-executor.ts#L107)

Queue a method call, executing it immediately if a slot is free or deferring
it until one opens.

Appends to the internal queue and may synchronously start the call; queued
calls preserve FIFO order. The returned promise mirrors the method outcome —
a thrown/rejected method (including a synchronous throw before any
promise exists) rejects it with the same reason, and its slot is always released.

#### Parameters

##### context

`unknown`

The `this` context for the method call.

##### args

`unknown`[]

The arguments to pass to the method.

#### Returns

`Promise`\<`D`\>

A promise that resolves (or rejects) with the method's result.

#### Example

```ts
const executor = new ThrottleAsyncExecutor(myAsyncMethod, 2);

// Queue a call.
const result = await executor.exec(this, ["arg1", "arg2"]);
```
