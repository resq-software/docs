# Function: isInteger()

> **isInteger**(`value`): `value is number`

Defined in: [packages/types/src/guards.ts:285](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L285)

Narrow `unknown` to an integral `number`.

**When to use**

Use before a modulo, a bit operation, or an array index — the places where
`2.5` produces garbage rather than an error.

**Details**

Unsigned and unbounded — the case `./numeric.js` leaves unclaimed, since it
owns `isPositiveInt` and `isNonNegativeInt`.

**Example** (Integrality, not sign or magnitude)

```ts doctest
import { isInteger } from "@resq-systems/types/guards";

isInteger(-7); // => true
isInteger(2.5); // => false
isInteger(2.0); // => true
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is number`

`true` when `value` is a finite whole number.

## See

[isSafeInteger](./isSafeInteger)

## Since

0.2.0
