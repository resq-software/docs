# Interface: JsonPayloadLimits

Defined in: [controls/payload.ts:28](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L28)

Bounds for [checkJsonPayloadLimits](../functions/checkJsonPayloadLimits).

## Properties

### maxArrayLength?

> `readonly` `optional` **maxArrayLength?**: `number`

Defined in: [controls/payload.ts:32](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L32)

Most entries in any single array. Defaults to 10 000.

***

### maxDepth?

> `readonly` `optional` **maxDepth?**: `number`

Defined in: [controls/payload.ts:30](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L30)

Deepest container nesting. Defaults to 100; values above 512 are clamped to 512.

***

### maxLength?

> `readonly` `optional` **maxLength?**: `number`

Defined in: [controls/payload.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L38)

Longest payload overall, in characters. Defaults to 5 000 000.

***

### maxObjectKeys?

> `readonly` `optional` **maxObjectKeys?**: `number`

Defined in: [controls/payload.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L34)

Most keys in any single object. Defaults to 2 000.

***

### maxStringLength?

> `readonly` `optional` **maxStringLength?**: `number`

Defined in: [controls/payload.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L36)

Longest single string value, in characters. Defaults to 1 000 000.
