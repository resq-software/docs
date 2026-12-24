# Function: narrowAll()

> **narrowAll**\<`A`, `B`\>(`values`, `guard`): `values is readonly B[]`

Defined in: [packages/types/src/narrow.ts:754](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L754)

All-or-nothing homogeneity check that narrows the caller's **own array in
place** — a type predicate on the parameter, not a new allocation and not a
sentinel return.

**When to use**

Use when an array must be entirely of one type before you touch it, and a
partially-valid array is a failure rather than something to salvage.

**Details**

Contrast with `values.filter(guard)`, which silently discards the elements
that failed and hands you a shorter array you did not ask for. Here, one bad
element means `false` and you still hold the original.

An empty array satisfies any guard (vacuous truth), matching
`Array.prototype.every`.

Filed under guards rather than refinements because it returns a type predicate
on its parameter (`values is readonly B[]`), so it belongs in an `if` — unlike
the value-returning narrowers around it.

**Example** (Accepting a JSON array only if it is homogeneous)

```ts doctest
import { isString } from "@resq-systems/types/guards";
import { narrowAll } from "@resq-systems/types/narrow";

const raw: readonly unknown[] = ["a", "b", "c"];

// `raw` is `readonly string[]` inside the true branch.
const joined = narrowAll(raw, isString) ? raw.join(",") : "mixed"; // => "a,b,c"
```

## Type Parameters

### A

`A`

The element type of the input array.

### B

`B`

The narrowed element type.

## Parameters

### values

readonly `A`[]

The array to check.

### guard

[`Refinement`](../../predicate/type-aliases/Refinement)\<`A`, `B`\>

The refinement applied to every element.

## Returns

`values is readonly B[]`

`true` when every element satisfies `guard`, narrowing `values` to
  `readonly B[]` in the calling scope.

## See

 - [ensure](./ensure)
 - [tryNarrow](./tryNarrow)

## Since

0.2.0
