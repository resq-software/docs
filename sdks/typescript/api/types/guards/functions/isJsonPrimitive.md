# Function: isJsonPrimitive()

> **isJsonPrimitive**(`value`): `value is JsonPrimitive`

Defined in: [packages/types/src/guards.ts:2213](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2213)

Narrow `unknown` to a [JsonPrimitive](../../json/type-aliases/JsonPrimitive) — `string`, `number`, `boolean`, or
`null`.

**When to use**

Use as the leaf case of a JSON walk, or to decide whether a value can be stored
as-is versus needing conversion.

**Details**

`./json.js` has always shipped the JSON *types* without the runtime half; these
four guards are it. Note that `NaN` and `±Infinity` pass, because they are
`number`s — `JSON.stringify` turns them into `null` rather than failing, which
the type system cannot express. Pair with [isFiniteNumber](./isFiniteNumber) when that
distinction matters.

**Example** (`bigint` is the notable exclusion)

```ts doctest
import { isJsonPrimitive } from "@resq-systems/types/guards";

isJsonPrimitive(null); // => true
isJsonPrimitive(1n); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is JsonPrimitive`

`true` when `value` is a JSON leaf.

## See

 - [isJsonValue](./isJsonValue)
 - [isFiniteNumber](./isFiniteNumber)

## Since

0.2.0
