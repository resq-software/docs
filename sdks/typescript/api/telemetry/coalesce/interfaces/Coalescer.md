# Interface: Coalescer

Defined in: [coalesce.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L79)

Accepts frames and publishes folded snapshots.

## Methods

### dispose()

> **dispose**(): `void`

Defined in: [coalesce.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L85)

Cancel any pending flush and ignore all further frames.

#### Returns

`void`

***

### flush()

> **flush**(): `void`

Defined in: [coalesce.ts:83](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L83)

Publish any pending value immediately rather than waiting for the tick.

#### Returns

`void`

***

### push()

> **push**(`raw`): `void`

Defined in: [coalesce.ts:81](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L81)

Offer a raw frame. Cheap: no work beyond `select` and `reduce`.

#### Parameters

##### raw

`string`

#### Returns

`void`
