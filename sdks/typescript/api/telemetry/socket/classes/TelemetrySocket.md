# Class: TelemetrySocket

Defined in: [socket.ts:89](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L89)

A reconnecting WebSocket shared by many consumers.

## Example

```ts
const socket = new TelemetrySocket({ url: "wss://host/fleet/ws" });
const off = socket.subscribe({ onMessage: (raw) => handle(JSON.parse(raw)) });
socket.connect();
socket.send("subscribe:ops");
// later: off(); socket.close();
```

## Constructors

### Constructor

> **new TelemetrySocket**(`options`): `TelemetrySocket`

Defined in: [socket.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L101)

#### Parameters

##### options

`Readonly`\<[`TelemetrySocketOptions`](../interfaces/TelemetrySocketOptions)\>

#### Returns

`TelemetrySocket`

## Accessors

### connected

#### Get Signature

> **get** **connected**(): `boolean`

Defined in: [socket.ts:114](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L114)

Whether the socket is currently open.

##### Returns

`boolean`

***

### state

#### Get Signature

> **get** **state**(): [`ConnectionState`](../../types/type-aliases/ConnectionState)

Defined in: [socket.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L109)

Current connection state.

##### Returns

[`ConnectionState`](../../types/type-aliases/ConnectionState)

## Methods

### close()

> **close**(): `void`

Defined in: [socket.ts:133](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L133)

Close intentionally and stop reconnecting.

#### Returns

`void`

***

### connect()

> **connect**(): `this`

Defined in: [socket.ts:124](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L124)

Open the connection (idempotent while already connecting/open).

If the socket factory throws, the error propagates and the state is
restored to what it was before the attempt, so `connect()` can be retried.

#### Returns

`this`

***

### send()

> **send**(`message`): `boolean`

Defined in: [socket.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L145)

Send a frame; returns `false` (no-op) when not open.

#### Parameters

##### message

`string`

#### Returns

`boolean`

***

### subscribe()

> **subscribe**(`subscription`): () =&gt; `void`

Defined in: [socket.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/socket.ts#L162)

Attach a consumer. Returns an unsubscribe function.

The same object may be subscribed more than once (e.g. a shared
module-level subscription used by two components). Each call is one hold:
the object stays attached until every disposer has run, and calling one
disposer repeatedly releases only its own hold.

#### Parameters

##### subscription

[`TelemetrySubscription`](../../types/interfaces/TelemetrySubscription)

#### Returns

() =&gt; `void`
