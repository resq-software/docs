# Function: isJsonArray()

> **isJsonArray**(`value`): `value is JsonArray`

Defined in: [packages/types/src/guards.ts:2255](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2255)

Narrow `unknown` to a [JsonArray](../../json/type-aliases/JsonArray) — an array whose every element is
itself valid JSON.

**When to use**

Use when an array must be provably serializable before it is cached, queued, or
written to a JSON column.

**Details**

Mutually recursive with [isJsonValue](./isJsonValue), which is why that one is a hoisted
`function` declaration rather than a `const`.

Indexes are read explicitly rather than through `Array.prototype.every`, which
skips holes. A sparse array is not JSON: `JSON.stringify(new Array(2))` is
`"[null,null]"`, so claiming `JsonValue` for it would claim a round-trip that
does not hold.

**Example** (Holes do not round-trip)

```ts doctest
import { isJsonArray } from "@resq-systems/types/guards";

isJsonArray([1, "a", null, { b: [] }]); // => true
isJsonArray([() => {}]); // => false
isJsonArray(new Array(2)); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is JsonArray`

`true` when `value` is an array of JSON values.

## See

 - [isJsonValue](./isJsonValue)
 - [isArray](./isArray)

## Since

0.2.0
