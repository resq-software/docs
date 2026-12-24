# Interface: TelemetrySubscription

Defined in: [types.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L51)

A consumer attached to the shared socket. Every callback is optional so a
consumer subscribes only to what it needs (raw frames, lifecycle, or both).

## Methods

### onClose()?

> `optional` **onClose**(): `void`

Defined in: [types.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L61)

Fired when the underlying socket closes (before any reconnect).

#### Returns

`void`

***

### onMessage()?

> `optional` **onMessage**(`data`): `void`

Defined in: [types.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L53)

Every raw text frame from the socket.

#### Parameters

##### data

`string`

#### Returns

`void`

***

### onOpen()?

> `optional` **onOpen**(): `void`

Defined in: [types.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L59)

Fired on every open — including immediately at subscribe time when the
socket is already connected — so late subscribers can (re)send channel
handshakes across reconnects.

#### Returns

`void`

***

### onStateChange()?

> `optional` **onStateChange**(`state`): `void`

Defined in: [types.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L63)

Fired whenever the connection state changes.

#### Parameters

##### state

[`ConnectionState`](../type-aliases/ConnectionState)

#### Returns

`void`
