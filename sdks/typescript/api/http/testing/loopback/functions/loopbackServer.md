# Function: loopbackServer()

> **loopbackServer**(`answer`, `options?`): `Effect`\<[`LoopbackServer`](../interfaces/LoopbackServer), `never`, `Scope`\>

Defined in: packages/http/src/testing/loopback.ts:469

[startLoopbackServer](./startLoopbackServer) as a scoped Effect: the server closes when the
scope does.

## Parameters

### answer

[`MockAnswer`](../../handler/type-aliases/MockAnswer)

### options?

[`TestDoubleOptions`](../../handler/interfaces/TestDoubleOptions)

## Returns

`Effect`\<[`LoopbackServer`](../interfaces/LoopbackServer), `never`, `Scope`\>

## Throws

A `TypeError` or `RangeError` when `answer` or `options` is invalid,
  when it is called rather than when the Effect runs.
