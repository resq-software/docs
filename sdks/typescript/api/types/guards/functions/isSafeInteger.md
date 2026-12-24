# Function: isSafeInteger()

> **isSafeInteger**(`value`): `value is number`

Defined in: [packages/types/src/guards.ts:320](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L320)

Narrow `unknown` to a safe integer — a whole number that survives the
IEEE-754 double round-trip exactly.

**When to use**

Use at the JSON boundary, on anything that is an identifier: database IDs,
snowflakes, sequence numbers, cursor offsets.

**Details**

A 64-bit database ID serialized as a JSON number and parsed back has *already*
lost precision by the time you see it: `9007199254740993` parses as
`9007199254740992`, and no later validation can recover the difference.
Catching it here is the difference between a loud rejection and two rows
quietly sharing an ID.

**Example** (Where the doubles run out)

```ts doctest
import { isSafeInteger } from "@resq-systems/types/guards";

isSafeInteger(2 ** 53 - 1); // => true
isSafeInteger(2 ** 53); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is number`

`true` when `value` is an integer within ±(2^53 − 1).

## See

 - [isInteger](./isInteger)
 - [isBigInt](./isBigInt)

## Since

0.2.0
