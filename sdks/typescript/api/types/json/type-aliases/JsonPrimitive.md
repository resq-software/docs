# Type Alias: JsonPrimitive

> **JsonPrimitive** = `boolean` \| `null` \| `string` \| `number`

Defined in: [packages/types/src/json.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/json.ts#L34)

A JSON primitive value: `boolean`, `null`, `string`, or `number`. Note that
`undefined` is **not** a primitive here — it is not representable in JSON, and
`number` nominally excludes `NaN` / `±Infinity` (which `JSON.stringify` emits
as `null`), though the type cannot enforce that finiteness.
