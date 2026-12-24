# Interface: CoalescedChannel\<T\>

Defined in: [react/use-coalesced-channel.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L57)

## Extends

- [`TelemetryChannel`](../../use-telemetry/interfaces/TelemetryChannel)

## Type Parameters

### T

`T`

## Properties

### coalesced

> **coalesced**: `number`

Defined in: [react/use-coalesced-channel.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L63)

Frames folded into another frame's render rather than causing one.

***

### connected

> **connected**: `boolean`

Defined in: [react/use-telemetry.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-telemetry.ts#L44)

Whether the shared socket is currently open.

#### Inherited from

[`TelemetryChannel`](../../use-telemetry/interfaces/TelemetryChannel).[`connected`](../../use-telemetry/interfaces/TelemetryChannel#connected)

***

### received

> **received**: `number`

Defined in: [react/use-coalesced-channel.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L61)

Frames accepted since mount, including ones folded away.

***

### value

> **value**: `T` \| `undefined`

Defined in: [react/use-coalesced-channel.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L59)

The most recently published value; `undefined` until the first flush.

## Methods

### send()

> **send**(`message`): `boolean`

Defined in: [react/use-telemetry.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-telemetry.ts#L46)

Send a frame on the shared socket; `false` when not open.

#### Parameters

##### message

`string`

#### Returns

`boolean`

#### Inherited from

[`TelemetryChannel`](../../use-telemetry/interfaces/TelemetryChannel).[`send`](../../use-telemetry/interfaces/TelemetryChannel#send)
