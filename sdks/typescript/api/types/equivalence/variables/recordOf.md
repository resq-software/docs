# Variable: recordOf

> `const` **recordOf**: \<`A`\>(`value`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`Readonly`\<`Record`\<`string`, `A`\>\>\>

Defined in: [packages/types/src/equivalence.ts:1017](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L1017)

A relation over open string-keyed records, built from one relation for every
value.

**When to use**

Use it for dictionaries whose keys are data rather than schema — HTTP headers,
a tag bag, a per-locale string table.

**Details**

Own enumerable string keys are counted on both sides first; a mismatch is
`false` before any value is compared. Then every key on the left must be an own
key of the right, and the two values must be equivalent. Key *order* is
irrelevant, which is what distinguishes this from [arrayOf](./arrayOf).

Inherited and symbol-keyed properties are not compared, matching the
`Record<string, A>` the type claims and matching `@resq-systems/helpers`'
`areObjectsShallowEqual`.

Preserves all three laws: it is a conjunction of key-set equality (itself an
equivalence relation) with a per-key pullback.

`equivalence` gets a `recordOf`; `order.ts` deliberately does **not**, because
records have no canonical key precedence and so no canonical ordering. Nothing
is missing there — the asymmetry is the point, and it is documented on both
sides.

**Example** (Same keys, same values, any order)

```ts doctest
import { eqNumber, recordOf } from "@resq-systems/types/equivalence";

const sameScores = recordOf(eqNumber);

sameScores({}, {}); // => true
sameScores({ a: 1, b: 2 }, { b: 2, a: 1 }); // => true
sameScores({ a: 1 }, { a: 1, b: 2 }); // => false
```

## Type Parameters

### A

`A`

The value type.

## Parameters

### value

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The relation applied to every value.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`Readonly`\<`Record`\<`string`, `A`\>\>\>

A relation over `Readonly<Record<string, A>>`.

## See

 - [structOf](./structOf)
 - [arrayOf](./arrayOf)

## Since

0.2.0
