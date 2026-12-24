# Interface: TelemetryChannel

Defined in: [react/use-telemetry.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-telemetry.ts#L42)

## Extended by

- [`CoalescedChannel`](../../use-coalesced-channel/interfaces/CoalescedChannel)

## Properties

### connected

> **connected**: `boolean`

Defined in: [react/use-telemetry.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-telemetry.ts#L44)

Whether the shared socket is currently open.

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
