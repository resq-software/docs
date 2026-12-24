# Interface: MqttSubscription

Defined in: [mqtt.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L75)

A consumer attached to the shared MQTT connection.

## Properties

### topic?

> `optional` **topic?**: `string`

Defined in: [mqtt.ts:81](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L81)

Topic filter to receive, supporting `+` and `#`. The filter is subscribed
on the broker and re-checked locally on delivery. Omit to receive every
message the source already sees, without subscribing anything new.

## Methods

### onClose()?

> `optional` **onClose**(): `void`

Defined in: [mqtt.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L90)

Fired when the connection drops, before any reconnect.

#### Returns

`void`

***

### onMessage()?

> `optional` **onMessage**(`topic`, `data`): `void`

Defined in: [mqtt.ts:83](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L83)

A message on a matching topic; `data` is the decoded payload.

#### Parameters

##### topic

`string`

##### data

`string`

#### Returns

`void`

***

### onOpen()?

> `optional` **onOpen**(): `void`

Defined in: [mqtt.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L88)

Fired on every connect — including immediately at subscribe time when the
connection is already up — so consumers can (re)issue handshakes.

#### Returns

`void`

***

### onStateChange()?

> `optional` **onStateChange**(`state`): `void`

Defined in: [mqtt.ts:92](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L92)

Fired whenever the connection state changes.

#### Parameters

##### state

[`ConnectionState`](../../types/type-aliases/ConnectionState)

#### Returns

`void`
