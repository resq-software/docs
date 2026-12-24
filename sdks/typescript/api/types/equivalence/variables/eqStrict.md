# Variable: eqStrict

> `const` **eqStrict**: \<`A`\>() =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/equivalence.ts:282](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L282)

Reference/value equality — raw `===`, deliberately **not** routed through
[make](./make).

**When to use**

Use it for object identity, where "the same" genuinely means "the same
reference": cache keys held by identity, `Set`-like membership, change
detection over immutable snapshots. For anything numeric use [eqNumber](./eqNumber);
for a domain-agnostic relation that is reflexive at every input use
[eqSameValue](./eqSameValue).

**Details**

A factory rather than a constant, so the caller pins `A` at the call site:
`eqStrict<Widget>()`. The returned function is shared, not freshly allocated.

The `eq` prefix is house style, matching `guards.ts`'s `isString`/`isNumber`.
It also keeps every instance in this module from shadowing a global — which is
what forces Effect into the `function Array_(…); export { Array_ as Array }`
dance in its own `Equivalence.ts`.

**Gotchas**

**This relation is not reflexive.** `eqStrict<number>()(NaN, NaN)` is `false`,
because `NaN === NaN` is `false`. It is the only export in this module that
breaks a law, and it breaks it on purpose, because `===` is exactly what some
callers want. Route numeric domains to [eqNumber](./eqNumber) and everything else to
[eqSameValue](./eqSameValue); reach for `eqStrict` only when you mean the operator.

It is also *not* the same relation as [eqSameValue](./eqSameValue): the two differ on
`NaN` and on `-0`. See [eqSameValue](./eqSameValue) for the full table.

**Example** (Identity, and the reflexivity hole)

```ts doctest
import { eqStrict } from "@resq-systems/types/equivalence";

const strict = eqStrict<number>();

strict(1, 1); // => true
strict(0, -0); // => true
strict(Number.NaN, Number.NaN); // => false
```

## Type Parameters

### A

`A`

The type the relation compares.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The `===` relation at `A`.

## See

 - [eqSameValue](./eqSameValue)
 - [eqNumber](./eqNumber)

## Since

0.2.0
