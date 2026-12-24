# Interface: ReconnectTimer

Defined in: [backoff.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L75)

## Methods

### cancel()

> **cancel**(): `void`

Defined in: [backoff.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L82)

Cancel a pending run; no-op when idle.

#### Returns

`void`

***

### pending()

> **pending**(): `boolean`

Defined in: [backoff.ts:86](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L86)

Whether a run is currently armed.

#### Returns

`boolean`

***

### reset()

> **reset**(): `void`

Defined in: [backoff.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L84)

Reset the underlying backoff schedule — call on a successful open.

#### Returns

`void`

***

### schedule()

> **schedule**(): `number`

Defined in: [backoff.ts:80](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L80)

Arm `task` after the next backoff delay (replacing any pending run).
Returns the delay used, mostly for logging / tests.

#### Returns

`number`
