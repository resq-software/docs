# Interface: CoalescedChannelOptions\<T\>

Defined in: [react/use-coalesced-channel.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L44)

## Type Parameters

### T

`T`

## Properties

### onClose?

> `optional` **onClose?**: () =&gt; `void`

Defined in: [react/use-coalesced-channel.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L54)

Called when the shared socket closes.

#### Returns

`void`

***

### onOpen?

> `optional` **onOpen?**: () =&gt; `void`

Defined in: [react/use-coalesced-channel.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L52)

Called when the shared socket opens, including replay for a late mount.

#### Returns

`void`

***

### reduce?

> `optional` **reduce?**: (`previous`, `next`) =&gt; `T`

Defined in: [react/use-coalesced-channel.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L48)

Fold consecutive frames. Defaults to latest-wins.

#### Parameters

##### previous

`T` \| `undefined`

##### next

`T`

#### Returns

`T`

***

### schedule?

> `optional` **schedule?**: [`FlushScheduler`](../../../coalesce/type-aliases/FlushScheduler)

Defined in: [react/use-coalesced-channel.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L50)

Defaults to one animation frame.

***

### select

> **select**: (`raw`) =&gt; `T` \| `undefined`

Defined in: [react/use-coalesced-channel.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L46)

Turn a raw frame into a value; `undefined` ignores the frame.

#### Parameters

##### raw

`string`

#### Returns

`T` \| `undefined`
