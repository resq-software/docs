# Interface: MqttTelemetrySourceOptions

Defined in: [mqtt.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L95)

## Properties

### connect

> **connect**: [`MqttClientFactory`](../type-aliases/MqttClientFactory)

Defined in: [mqtt.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L99)

Client factory. Required — there is no global MQTT implementation.

***

### onError?

> `optional` **onError?**: [`SubscriberErrorHandler`](../../notify/type-aliases/SubscriberErrorHandler)

Defined in: [mqtt.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L109)

Receives errors thrown by subscriber callbacks. A throwing subscriber is
always isolated (every other subscriber still gets the event and the
source's own state is unaffected); this only decides where the error goes.
Defaults to `console.error` (never rethrown, so one broken subscriber cannot
crash the process); an `onError` that throws is reported there too.

***

### topics?

> `optional` **topics?**: readonly `string`[]

Defined in: [mqtt.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L101)

Topic filters subscribed on every connect, regardless of subscribers.

***

### url

> **url**: `string`

Defined in: [mqtt.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L97)

Broker URL, e.g. `wss://broker.example.com:8084/mqtt`.
