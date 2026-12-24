# Function: isFiniteNumber()

> **isFiniteNumber**(`value`): `value is number`

Defined in: [packages/types/src/guards.ts:254](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L254)

Narrow `unknown` to a `number` that is neither `NaN` nor `±Infinity`.

**When to use**

Use before arithmetic, comparison, indexing, or serialization — which is to say,
almost everywhere someone reaches for [isNumber](./isNumber).

**Details**

A `NaN` that survives a guard does not throw — it propagates, turning every
downstream sum, average, and comparison into `NaN` or `false` until something
far away renders "NaN" to a user. Reject it at the boundary.

**Example** (Rejecting the two non-numbers that are `number`s)

```ts doctest
import { isFiniteNumber } from "@resq-systems/types/guards";

isFiniteNumber(0); // => true
isFiniteNumber(Number.NaN); // => false
isFiniteNumber(Number.POSITIVE_INFINITY); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is number`

`true` when `value` is a finite primitive number.

## See

 - [isNumber](./isNumber)
 - [isInRange](./isInRange)

## Since

0.2.0
