# Variable: arrayOf

> `const` **arrayOf**: \<`A`\>(`item`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<readonly `A`[]\>

Defined in: [packages/types/src/equivalence.ts:872](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L872)

A relation over arrays, built from one relation for every element.

**When to use**

Use it for homogeneous, order-significant sequences where element sameness is
itself a choice — a list of ids compared by id, a list of dates compared by
instant.

**Details**

Length equality is checked first and ANDed with the positional comparison.
Length equality is itself an equivalence relation, so the conjunction stays
lawful, and `[]` is equivalent to `[]`.

Order matters. Two arrays holding the same elements in different orders are
not equivalent — that would need a multiset relation, which is a different
function with a different cost.

Named `arrayOf` to sit beside `predicate.ts`'s
`arrayOf`/`recordOf`/`structOf`/`tupleOf` family rather than Effect's
PascalCase `Array`, which shadows the global and forces an export alias to work
around it.

**Gotchas**

Elements are read by index, so a **sparse array** hole reads as `undefined`.
`[1, , 3]` and `[1, undefined, 3]` are therefore equivalent under
`arrayOf(eq)` whenever `eq(undefined, undefined)` holds. This mirrors index
access rather than `Object.hasOwn`, which is the behavior a positional
comparison should have.

**Example** (Element-wise, order-sensitive, empty-safe)

```ts doctest
import { arrayOf, eqString } from "@resq-systems/types/equivalence";

const sameStrings = arrayOf(eqString);

sameStrings([], []); // => true
sameStrings(["a", "b"], ["a", "b"]); // => true
sameStrings(["a", "b"], ["b", "a"]); // => false
sameStrings(["a"], ["a", "b"]); // => false
```

## Type Parameters

### A

`A`

The element type.

## Parameters

### item

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The relation applied at every position.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<readonly `A`[]\>

A relation over `readonly A[]`.

## See

 - [tupleOf](./tupleOf)
 - [recordOf](./recordOf)

## Since

0.2.0
