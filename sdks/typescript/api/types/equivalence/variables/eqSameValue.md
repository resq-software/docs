# Variable: eqSameValue

> `const` **eqSameValue**: \<`A`\>() =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/equivalence.ts:335](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L335)

SameValue equality — `Object.is`.

**When to use**

Use it as the domain-agnostic default when you want a *lawful* relation and
have nothing more specific: it is the only export here that is reflexive at
every input of every type, `NaN` included.

**Details**

Not in Effect's set, and not a synonym for either neighbour. [eqStrict](./eqStrict),
`eqSameValue` and [eqNumber](./eqNumber) disagree on exactly two inputs:

| pair | `eqStrict` | `eqSameValue` | `eqNumber` |
| --- | --- | --- | --- |
| `(NaN, NaN)` | `false` | `true` | `true` |
| `(0, -0)` | `true` | `false` | `true` |

Everywhere else all three agree. Pick by which of those two answers you want:
`eqSameValue` distinguishes the two zeroes, `eqNumber` does not, and only
`eqStrict` fails at `NaN`.

It earns its place on evidence rather than symmetry — `Object.is` is already
the comparison inside `@resq-systems/helpers`' `areArraysShallowEqual` and
`areObjectsShallowEqual`, so this is the equivalence with live call sites in
this workspace.

Like [eqStrict](./eqStrict) this is a factory so the caller pins `A`, and the
returned function is shared rather than freshly allocated.

**Example** (Reflexive at `NaN`, and it splits the zeroes)

```ts doctest
import { eqSameValue } from "@resq-systems/types/equivalence";

const sameValue = eqSameValue<number>();

sameValue(1, 1); // => true
sameValue(Number.NaN, Number.NaN); // => true
sameValue(0, -0); // => false
```

## Type Parameters

### A

`A`

The type the relation compares.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The `Object.is` relation at `A`.

## See

 - [eqStrict](./eqStrict)
 - [eqNumber](./eqNumber)

## Since

0.2.0
