# Interface: CoalescedSnapshot\<T\>

Defined in: [coalesce.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L50)

What a flush publishes. Counts let a console prove coalescing is working.

## Type Parameters

### T

`T`

## Properties

### coalesced

> **coalesced**: `number`

Defined in: [coalesce.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L56)

Frames folded into another frame's render rather than causing one.

***

### received

> **received**: `number`

Defined in: [coalesce.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L54)

Frames accepted since creation, including ones folded away.

***

### value

> **value**: `T`

Defined in: [coalesce.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L52)

The folded value.
