# Interface: BackoffOptions

Defined in: [backoff.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L36)

## Properties

### factor?

> `optional` **factor?**: `number`

Defined in: [backoff.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L40)

Multiplier applied after each handed-out delay (default 2).

***

### initialDelayMs?

> `optional` **initialDelayMs?**: `number`

Defined in: [backoff.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L38)

First retry delay in ms (default 1000).

***

### maxDelayMs?

> `optional` **maxDelayMs?**: `number`

Defined in: [backoff.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L42)

Upper bound for any single delay in ms (default 30000).
