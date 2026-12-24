# Function: isBigInt()

> **isBigInt**(`value`): `value is bigint`

Defined in: [packages/types/src/guards.ts:426](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L426)

Narrow `unknown` to `bigint`.

**When to use**

Use when a value may carry an integer wider than a double — a 64-bit ID, a
nanosecond timestamp, a token amount — and you are about to branch on that.

**Details**

`bigint` is **not** a [JsonPrimitive](../../json/type-aliases/JsonPrimitive): `JSON.stringify` does not
serialize it, it throws a `TypeError`. If a value reaches a serialization
boundary and this guard says `true`, convert it to a string first.

**Example** (Distinguishing a bigint from a number)

```ts doctest
import { isBigInt } from "@resq-systems/types/guards";

isBigInt(1n); // => true
isBigInt(1); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is bigint`

`true` when `value` is a bigint.

## See

 - [isSafeInteger](./isSafeInteger)
 - [isJsonPrimitive](./isJsonPrimitive)

## Since

0.2.0
