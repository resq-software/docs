# Interface: MqttClientLike

Defined in: [mqtt.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L61)

The minimal MQTT client surface this source depends on. `mqtt.js`'s client
satisfies it structurally.

## Methods

### end()

> **end**(`force?`): `void`

Defined in: [mqtt.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L68)

#### Parameters

##### force?

`boolean`

#### Returns

`void`

***

### on()

#### Call Signature

> **on**(`event`, `handler`): `void`

Defined in: [mqtt.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L62)

##### Parameters

###### event

`"connect"` \| `"reconnect"` \| `"close"`

###### handler

() =&gt; `void`

##### Returns

`void`

#### Call Signature

> **on**(`event`, `handler`): `void`

Defined in: [mqtt.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L63)

##### Parameters

###### event

`"error"`

###### handler

(`error`) =&gt; `void`

##### Returns

`void`

#### Call Signature

> **on**(`event`, `handler`): `void`

Defined in: [mqtt.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L64)

##### Parameters

###### event

`"message"`

###### handler

(`topic`, `payload`) =&gt; `void`

##### Returns

`void`

***

### publish()

> **publish**(`topic`, `payload`): `void`

Defined in: [mqtt.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L67)

#### Parameters

##### topic

`string`

##### payload

`string`

#### Returns

`void`

***

### subscribe()

> **subscribe**(`topic`): `void`

Defined in: [mqtt.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L65)

#### Parameters

##### topic

`string`

#### Returns

`void`

***

### unsubscribe()

> **unsubscribe**(`topic`): `void`

Defined in: [mqtt.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/mqtt.ts#L66)

#### Parameters

##### topic

`string`

#### Returns

`void`
