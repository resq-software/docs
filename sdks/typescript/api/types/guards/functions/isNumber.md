# Function: isNumber()

> **isNumber**(`value`): `value is number`

Defined in: [packages/types/src/guards.ts:221](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L221)

Narrow `unknown` to `number`.

**When to use**

Use when you genuinely mean "the `typeof` answer is `number`" — reflection, a
serializer's type switch, a debug formatter. For anything arithmetic, reach for
[isFiniteNumber](./isFiniteNumber) instead.

**Details**

This returns `true` for `NaN`. That is the `typeof` operator's answer and it is
the behavior `@resq-systems/helpers` has always shipped, so it stays — changing
it would silently break every existing caller. `NaN` is a `number` the way
`null` is an `object`: technically correct, rarely what you meant.

**Gotchas**

`isNumber(Number.NaN)` is `true`. If you are about to do arithmetic, compare,
index, or serialize, you want [isFiniteNumber](./isFiniteNumber) — it rejects `NaN` and
`±Infinity`. A `NaN` that survives a guard does not throw; it propagates.

**Example** (The `NaN` answer, in full)

```ts doctest
import { isNumber } from "@resq-systems/types/guards";

isNumber(42); // => true
isNumber(Number.NaN); // => true
isNumber("42"); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is number`

`true` when `value` is a primitive number, **including `NaN`**.

## See

[isFiniteNumber](./isFiniteNumber)

## Since

0.2.0
