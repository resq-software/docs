# Interface: SettledEvent

Defined in: [packages/http/src/types.ts:147](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L147)

What [FetcherOptions.onSettled](./FetcherOptions#onsettled) receives once a call has ended.

## Properties

### attempts

> `readonly` **attempts**: `number`

Defined in: [packages/http/src/types.ts:157](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L157)

The attempts this call made, counting the one a failure or an interruption
ended. A call that ends before its first attempt (a pre-flight rejection)
reports `1`, as its error's `attempt` does. It is this call's own count: a
nested fetcher's error that a custom client passes on keeps its own
`attempt`, which can differ.

***

### durationMs

> `readonly` **durationMs**: `number`

Defined in: [packages/http/src/types.ts:163](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L163)

From when the call started running, before pre-flight, to when it ended,
in milliseconds. It can be a little longer than
[FetcherResponse.durationMs](./FetcherResponse#durationms), which starts after pre-flight.

***

### error?

> `readonly` `optional` **error?**: [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

Defined in: [packages/http/src/types.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L174)

The failure the call ended with, for `"failure"`. Absent only when the call
died of a defect rather than a typed failure (in legacy mode, an
[FetcherOptions.onError](./FetcherOptions#onerror) that throws), which is never passed on.

***

### outcome

> `readonly` **outcome**: [`SettledOutcome`](../type-aliases/SettledOutcome)

Defined in: [packages/http/src/types.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L149)

How the call ended.

***

### status?

> `readonly` `optional` **status?**: `number`

Defined in: [packages/http/src/types.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L168)

The final response's status: on success, and on a failure that carries
one (a status error, or a `deadline` error after a status error).
