# Variable: tupleOf

> `const` **tupleOf**: \<`T`\>(`elements`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`{ readonly [K in keyof T]: T[K] extends Equivalence<infer A> ? A : never }`\>

Defined in: [packages/types/src/equivalence.ts:796](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L796)

A relation over a tuple, built from one relation per position.

**When to use**

Use it for fixed-arity positional data — a coordinate pair, a `[key, value]`
entry, a parsed triple — where each slot has its own notion of sameness.

**Details**

Element order is the tuple's order, and the result infers precisely:
`tupleOf([eqString, eqNumber])` is an `Equivalence<readonly [string, number]>`.

The element constraint is `Equivalence<never>`, the top of the contravariant
family, rather than `Equivalence<any>`. Effect uses `any` here; this package
forbids it, and `never` is both stricter and sufficient.

Lengths are checked before any element is compared, so this stays total even
when a value is widened past its declared tuple type at a boundary. That is a
deliberate asymmetry with `order.tupleOf`, which does not length-check.

Preserves all three laws: a conjunction of per-position pullbacks is an
intersection of equivalence relations.

**Example** (A `[name, age]` pair)

```ts doctest
import { eqNumber, eqString, tupleOf } from "@resq-systems/types/equivalence";

const samePair = tupleOf([eqString, eqNumber]);

samePair(["Ada", 36], ["Ada", 36]); // => true
samePair(["Ada", 36], ["Ada", 41]); // => false
```

## Type Parameters

### T

`T` *extends* readonly [`Equivalence`](../type-aliases/Equivalence)\<`never`\>[]

The tuple of element relations, captured with `const` so the
  positions survive inference.

## Parameters

### elements

`T`

One relation per position, in order.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`{ readonly [K in keyof T]: T[K] extends Equivalence<infer A> ? A : never }`\>

A relation over the tuple those relations describe.

## See

 - [arrayOf](./arrayOf)
 - [structOf](./structOf)

## Since

0.2.0
