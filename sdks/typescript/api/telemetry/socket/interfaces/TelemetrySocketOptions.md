# Interface: TelemetrySocketOptions

Defined in: [socket.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L47)

## Extended by

- [`TelemetryProviderProps`](../../react/telemetry-provider/interfaces/TelemetryProviderProps)

## Properties

### backoff?

> `optional` **backoff?**: [`BackoffOptions`](../../backoff/interfaces/BackoffOptions)

Defined in: [socket.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L56)

Reconnect backoff tuning.

***

### connect?

> `optional` **connect?**: [`WebSocketFactory`](../../types/type-aliases/WebSocketFactory)

Defined in: [socket.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L54)

WebSocket implementation factory. Defaults to the global `WebSocket`;
inject one to run under Node (`ws`) or in tests.

***

### onError?

> `optional` **onError?**: [`SubscriberErrorHandler`](../../notify/type-aliases/SubscriberErrorHandler)

Defined in: [socket.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L64)

Receives errors thrown by subscriber callbacks. A throwing subscriber is
always isolated (every other subscriber still gets the event and the
socket's own state is unaffected); this only decides where the error goes.
Defaults to `console.error` (never rethrown, so one broken subscriber cannot
crash the process); an `onError` that throws is reported there too.

***

### url

> **url**: `string`

Defined in: [socket.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L49)

WebSocket URL to connect to (e.g. `wss://host/fleet/ws`).
