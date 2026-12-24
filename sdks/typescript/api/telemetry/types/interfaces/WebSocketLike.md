# Interface: WebSocketLike

Defined in: [types.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L34)

The minimal WebSocket surface the client relies on. Both the browser
`WebSocket` and the Node `ws` package satisfy this structurally, so the
transport stays environment-agnostic and free of a DOM dependency.

## Properties

### onclose

> **onclose**: ((`event`) =&gt; `void`) \| `null`

Defined in: [types.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L40)

***

### onerror

> **onerror**: ((`event`) =&gt; `void`) \| `null`

Defined in: [types.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L41)

***

### onmessage

> **onmessage**: ((`event`) =&gt; `void`) \| `null`

Defined in: [types.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L39)

***

### onopen

> **onopen**: ((`event`) =&gt; `void`) \| `null`

Defined in: [types.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L38)

***

### readyState

> `readonly` **readyState**: `number`

Defined in: [types.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L35)

## Methods

### close()

> **close**(`code?`, `reason?`): `void`

Defined in: [types.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L37)

#### Parameters

##### code?

`number`

##### reason?

`string`

#### Returns

`void`

***

### send()

> **send**(`data`): `void`

Defined in: [types.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/types.ts#L36)

#### Parameters

##### data

`string`

#### Returns

`void`
