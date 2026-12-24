# Function: isInRange()

> **isInRange**(`min`, `max`): [`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`number`\>

Defined in: [packages/types/src/guards.ts:361](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L361)

Build a guard for numbers inside the **inclusive** range `[min, max]`.

**When to use**

Use when the bounds are fixed by the domain and the check gets reused — a
percentage, a latitude, an HTTP status class — so the guard can be stored once
and handed to `Array.prototype.filter`, `predicate.ts#anyOf`, or a struct field
check.

**Details**

Curried rather than `(value, min, max)` on purpose: storing it
(`const isPercent = isInRange(0, 100)`) reads better and composes.

`NaN` fails both comparisons and is therefore rejected; `±Infinity` is
accepted only when the corresponding bound admits it.

**Example** (A reusable percentage check)

```ts doctest
import { isInRange } from "@resq-systems/types/guards";

const isPercent = isInRange(0, 100);

isPercent(0); // => true
isPercent(100); // => true
isPercent(101); // => false
isPercent(Number.NaN); // => false
```

## Parameters

### min

`number`

Inclusive lower bound.

### max

`number`

Inclusive upper bound.

## Returns

[`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`number`\>

A guard narrowing `unknown` to `number`.

## See

 - [isFiniteNumber](./isFiniteNumber)
 - [isOneOf](./isOneOf)

## Since

0.2.0
