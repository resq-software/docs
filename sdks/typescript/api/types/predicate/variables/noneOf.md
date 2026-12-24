# Variable: noneOf

> `const` **noneOf**: \<`A`, `B`, `Rest`\>(`first`, ...`rest`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `Exclude`\<`A`, `B` \| [`OutUnion`](../namespaces/Refinement/type-aliases/OutUnion)\<`Rest`\>\>\>

Defined in: [packages/types/src/predicate.ts:1284](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1284)

Variadic [not](../functions/not) — passes only when *no* guard passes.

**When to use**

Use it for the reject-a-set-of-shapes case, which otherwise turns into a stack
of `!isX(v) && !isY(v)` that narrows nothing.

**Details**

Carries the same union-only caveat as [not](../functions/not): the subtraction is visible in
the type only when the input is a union. Variadic, so it is structurally
ineligible for a data-last form.

**Gotchas**

`noneOf` **is** the n-ary generalization of NOR, which is why no separate `nor`
export exists: `noneOf(p, q)` is exactly `not(or(p, q))`. Unlike
[exactlyOne](./exactlyOne) versus parity-XOR, the generalization is the obvious one and
holds at every arity, so a second name for the arity-2 case would have bought
nothing.

**Example** (Rejecting a set of members of a union)

```ts doctest
import { noneOf, type Refinement } from "@resq-systems/types/predicate";

type Animal = "cat" | "dog" | "fish";
const isCat: Refinement<Animal, "cat"> = (value): value is "cat" => value === "cat";
const isDog: Refinement<Animal, "dog"> = (value): value is "dog" => value === "dog";

const isFish = noneOf(isCat, isDog);

isFish("fish"); // => true
isFish("cat"); // => false
```

## Type Parameters

### A

`A`

The shared input type, inferred from `first`.

### B

`B` *extends* `A`

What `first` proves.

### Rest

`Rest` *extends* readonly [`Refinement`](../type-aliases/Refinement)\<`A`, `A`\>[]

The tuple of remaining guards.

## Parameters

### first

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

The first guard to reject.

### rest

...`Rest`

Any number of further guards to reject.

## Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `Exclude`\<`A`, `B` \| [`OutUnion`](../namespaces/Refinement/type-aliases/OutUnion)\<`Rest`\>\>\>

A guard proving `A` minus everything they prove.

## See

 - [not](../functions/not)
 - [nand](./nand)
 - [anyOf](./anyOf)

## Since

0.2.0
