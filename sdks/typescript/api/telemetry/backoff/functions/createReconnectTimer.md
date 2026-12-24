# Function: createReconnectTimer()

> **createReconnectTimer**(`task`, `backoff?`): [`ReconnectTimer`](../interfaces/ReconnectTimer)

Defined in: [backoff.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/backoff.ts#L95)

Bind a backoff schedule to a single pending `setTimeout`.

## Parameters

### task

() =&gt; `void`

Reconnect callback (e.g. the socket's `connect()` closure).

### backoff?

[`Backoff`](../interfaces/Backoff) = `...`

Schedule to consume; defaults to `createBackoff()`.

## Returns

[`ReconnectTimer`](../interfaces/ReconnectTimer)
