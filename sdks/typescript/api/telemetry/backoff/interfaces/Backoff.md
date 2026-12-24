# Interface: Backoff

Defined in: [backoff.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L45)

## Methods

### attempts()

> **attempts**(): `number`

Defined in: [backoff.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L51)

Number of delays handed out since the last reset.

#### Returns

`number`

***

### nextDelayMs()

> **nextDelayMs**(): `number`

Defined in: [backoff.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L47)

Delay for the next attempt, advancing the schedule.

#### Returns

`number`

***

### peekDelayMs()

> **peekDelayMs**(): `number`

Defined in: [backoff.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L49)

The delay the next `nextDelayMs()` will return, without advancing.

#### Returns

`number`

***

### reset()

> **reset**(): `void`

Defined in: [backoff.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L53)

Return to the initial delay — call after a successful connect.

#### Returns

`void`
