# Type Alias: Refinement\<A, B\>

> **Refinement**\<`A`, `B`\> = (`value`) =&gt; `value is B`

Defined in: [packages/types/src/predicate.ts:292](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L292)

A predicate that also narrows: it proves the value is a `B`, not merely that
some test passed.

**When to use**

Use it as the type of anything whose `true` answer should survive into the
branch that follows — every leaf guard in `@resq-systems/types/guards` and every
narrowing combinator here is one.

**Details**

The `B extends A` constraint is what makes [and](../variables/and), [or](../variables/or), and
[compose](../variables/compose) sound — without it, intersecting two "proofs" could produce a
type no value can inhabit. Every combinator here and every leaf guard is
structurally a `Refinement`, so nothing has to import this interface to
interoperate with it.

`out B` is what makes `Refinement<A, "cat">` usable where a
`Refinement<A, "cat" | "dog">` is wanted: proving the narrower claim implies the
broader one.

`in A` and `out B` carry the same two justifications spelled out on
[Predicate](./Predicate) — a checked assertion against a silent variance flip, and a
measurement the checker gets to skip. The `interface` form is house style for
the namespace pairing below, not a compiler requirement; see [Predicate](./Predicate).

**Example** (Two guards over different domains)

```ts doctest
import { type Refinement } from "@resq-systems/types/predicate";

const isNonEmpty: Refinement<string, string> = (value): value is string =>
  value.length > 0;

type Animal = "cat" | "dog";
const isCat: Refinement<Animal, "cat"> = (value): value is "cat" => value === "cat";

isNonEmpty(""); // => false
isCat("cat"); // => true
```

## Type Parameters

### A

`A`

The input type the guard accepts.

### B

`B` *extends* `A`

The narrower type it proves, constrained to a subtype of `A`.

## Parameters

### value

`A`

## Returns

`value is B`

## See

 - [Predicate](./Predicate)
 - [TypeGuard](./TypeGuard)

## Since

0.2.0
