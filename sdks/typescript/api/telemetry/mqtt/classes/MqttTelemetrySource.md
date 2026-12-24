# Class: MqttTelemetrySource

Defined in: [mqtt.ts:152](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L152)

A topic-addressed MQTT telemetry source shared by many consumers.

## Example

```ts
import mqtt from "mqtt";

const source = new MqttTelemetrySource({
  url: "wss://broker.example.com:8084/mqtt",
  connect: (url) => mqtt.connect(url) as unknown as MqttClientLike,
});

const off = source.subscribe({
  topic: "uagv/v2/resq/+/state",
  onMessage: (topic, data) => update(topic, JSON.parse(data)),
});

source.connect();
// later: off(); source.close();
```

## Constructors

### Constructor

> **new MqttTelemetrySource**(`options`): `MqttTelemetrySource`

Defined in: [mqtt.ts:166](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L166)

#### Parameters

##### options

`Readonly`\<[`MqttTelemetrySourceOptions`](../interfaces/MqttTelemetrySourceOptions)\>

#### Returns

`MqttTelemetrySource`

## Accessors

### connected

#### Get Signature

> **get** **connected**(): `boolean`

Defined in: [mqtt.ts:179](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L179)

Whether the connection is currently up.

##### Returns

`boolean`

***

### state

#### Get Signature

> **get** **state**(): [`ConnectionState`](../../types/type-aliases/ConnectionState)

Defined in: [mqtt.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L174)

Current connection state.

##### Returns

[`ConnectionState`](../../types/type-aliases/ConnectionState)

## Methods

### close()

> **close**(): `void`

Defined in: [mqtt.ts:198](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L198)

Close intentionally and stop reconnecting.

#### Returns

`void`

***

### connect()

> **connect**(): `this`

Defined in: [mqtt.ts:189](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L189)

Open the connection (idempotent while already connecting/open).

If the client factory throws, the error propagates and the state is
restored to what it was before the attempt, so `connect()` can be retried.

#### Returns

`this`

***

### publish()

> **publish**(`topic`, `message`): `boolean`

Defined in: [mqtt.ts:207](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L207)

Publish a message; returns `false` (no-op) when not connected.

#### Parameters

##### topic

`string`

##### message

`string`

#### Returns

`boolean`

***

### subscribe()

> **subscribe**(`subscription`): () =&gt; `void`

Defined in: [mqtt.ts:215](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L215)

Attach a consumer. Returns an unsubscribe function.

#### Parameters

##### subscription

[`MqttSubscription`](../interfaces/MqttSubscription)

#### Returns

() =&gt; `void`
