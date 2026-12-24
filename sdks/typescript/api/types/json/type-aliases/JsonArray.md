# Type Alias: JsonArray

> **JsonArray** = [`JsonValue`](./JsonValue)[]

Defined in: [packages/types/src/json.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/json.ts#L40)

A JSON array holding any valid JSON values. Elements are always present (no
holes); a sparse slot serializes as `null`, so treat the type as dense.
