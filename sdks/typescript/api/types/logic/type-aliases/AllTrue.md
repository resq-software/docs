# Type Alias: AllTrue\<T\>

> **AllTrue**\<`T`\> = \[`T`\[`number`\]\] *extends* \[`true`\] ? `true` : `false`

Defined in: [packages/types/src/logic.ts:471](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L471)

Variadic conjunction — `true` when every member of the tuple is `true`.

**When to use**

Use to fold a list of computed conditions into one answer; the type-level
counterpart to a runtime `allOf` predicate combinator.

**Details**

An empty tuple is `true`, matching both the mathematical convention for an
empty conjunction and `Array.prototype.every`. An unbounded `boolean[]` cannot
prove all-true and is `false`.

Named `AllTrue` rather than `Every`, which reads like an array-method helper
and would invite a collision with `collection.ts`.

**Example** (Folding several probes into one condition)

```ts doctest
import type { AllTrue } from "@resq-systems/types/logic";

const allHold: AllTrue<[true, true, true]> = true;
const oneFails: AllTrue<[true, false, true]> = false;
// Vacuously true, as an empty conjunction should be.
const empty: AllTrue<[]> = true;
```

## Type Parameters

### T

`T` *extends* readonly `boolean`[]

A tuple of boolean literals.

## See

 - [And](./And)
 - [AnyTrue](./AnyTrue)

## Since

0.2.0
