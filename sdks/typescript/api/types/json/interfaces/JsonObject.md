# Interface: JsonObject

Defined in: [packages/types/src/json.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/json.ts#L52)

A JSON object keyed by strings, with JSON values.

The `| undefined` in the value type models keys that may be **absent** from
the serialized form: `JSON.stringify` drops a property whose value is
`undefined` entirely rather than emitting `"key": undefined`. So a member
typed `undefined` means "may be omitted", not "serializes to a literal
undefined" — round-tripping such a key through `stringify`/`parse` yields an
object without it.

## Indexable

> \[`key`: `string`\]: [`JsonValue`](../type-aliases/JsonValue) \| `undefined`
