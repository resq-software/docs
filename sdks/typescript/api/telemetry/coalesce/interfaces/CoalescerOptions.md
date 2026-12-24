# Interface: CoalescerOptions\<T\>

Defined in: [coalesce.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L59)

## Type Parameters

### T

`T`

## Properties

### onFlush

> **onFlush**: (`snapshot`) =&gt; `void`

Defined in: [coalesce.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L73)

Publishes a folded value. Called at most once per scheduler tick.

#### Parameters

##### snapshot

[`CoalescedSnapshot`](./CoalescedSnapshot)\<`T`\>

#### Returns

`void`

***

### reduce?

> `optional` **reduce?**: (`previous`, `next`) =&gt; `T`

Defined in: [coalesce.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L71)

Fold a new frame into what is already pending. Defaults to latest-wins.
`previous` is the pending value if one exists, otherwise the last value
published — so an accumulator stays continuous across flushes.

#### Parameters

##### previous

`T` \| `undefined`

##### next

`T`

#### Returns

`T`

***

### schedule?

> `optional` **schedule?**: [`FlushScheduler`](../type-aliases/FlushScheduler)

Defined in: [coalesce.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L75)

Defaults to one animation frame, falling back to a macrotask.

***

### select

> **select**: (`raw`) =&gt; `T` \| `undefined`

Defined in: [coalesce.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L65)

Turn a raw frame into a value. Return `undefined` to ignore the frame —
that is how a channel filters messages it does not care about, and how a
malformed payload is dropped rather than propagated.

#### Parameters

##### raw

`string`

#### Returns

`T` \| `undefined`
