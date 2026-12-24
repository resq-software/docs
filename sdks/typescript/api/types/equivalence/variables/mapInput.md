# Variable: mapInput

> `const` **mapInput**: \<`A`, `B`\>(`self`, `f`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`B`\>

Defined in: [packages/types/src/equivalence.ts:526](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L526)

Contravariant pullback: compare a projection of the inputs instead of the
inputs themselves.

**When to use**

Use it to build every domain-specific relation you need out of the handful of
primitives here — "same by id" is `mapInput(eqString, (u: User) => u.id)`,
"case-insensitively equal" is
`mapInput(eqString, (s: string) => s.toLowerCase())`. Then join the pieces with
[combine](./combine).

**Details**

Deliberately the same name as `predicate.mapInput` and `order.mapInput`: it is
one concept at three types. Never introduce `contramap`, `on` or `by` as a
second name for it.

Preserves all three laws **provided `f` is pure and deterministic**: the
pullback of an equivalence relation along a function is an equivalence
relation. The result routes through [make](./make), so identical references
short-circuit before `f` runs at all.

**Gotchas**

A nondeterministic `f` breaks reflexivity, and `make`'s reference check hides
only the easiest case: `eq(a, a)` still answers `true` because `a === a`, while
`eq(a, b)` for two structurally identical but distinct values becomes a coin
flip. `f` must be a function of its argument and nothing else — no clock, no
counter, no randomness.

This is data-first only and can never be dualized. Its second parameter is an
arbitrary `(value: B) => A`, a shape that **every** `Equivalence`, `Order`,
`Predicate` and `Filter` structurally satisfies, so a data-last resolution
would silently pick a nonsense branch — the one failure mode argument-count
dispatch cannot catch. `predicate.mapInput` is excluded for exactly this
reason.

**Example** (Case-insensitive string equivalence)

```ts doctest
import { eqString, mapInput } from "@resq-systems/types/equivalence";

const caseInsensitive = mapInput(eqString, (value: string) => value.toLowerCase());

caseInsensitive("Hello", "HELLO"); // => true
caseInsensitive("Hello", "World"); // => false
```

## Type Parameters

### A

`A`

The type the existing relation compares.

### B

`B`

The type the resulting relation compares.

## Parameters

### self

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The relation to reuse.

### f

(`value`) =&gt; `A`

Pure projection from the new type to the old one.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`B`\>

A relation over `B`.

## See

 - [combine](./combine)
 - [eqDate](./eqDate)

## Since

0.2.0
