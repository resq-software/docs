# Variable: anyOf

> `const` **anyOf**: \<`A`, `B`, `Rest`\>(`first`, ...`rest`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `A` & (`B` \| [`OutUnion`](../namespaces/Refinement/type-aliases/OutUnion)\<`Rest`\>)\>

Defined in: [packages/types/src/predicate.ts:1228](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1228)

Variadic [or](./or) — passes when at least one guard passes, unioning their
proofs.

**When to use**

Use it for "one of these shapes" across three or more alternatives — JSON
scalars, a set of message variants, a list of accepted encodings.

**Details**

Same first-parameter reshape, and the same reason, as [allOf](./allOf). The result
is the exact union and not a widening: `anyOf(isString, isNumber, isBoolean)`
narrows `unknown` to `string | number | boolean` and nothing coarser.

Variadic, so it is structurally ineligible for a data-last form.

**Example** (A JSON scalar guard)

```ts doctest
import { anyOf } from "@resq-systems/types/predicate";
import { isBoolean, isNull, isNumber, isString } from "@resq-systems/types/guards";

const isJsonScalar = anyOf(isString, isNumber, isBoolean, isNull);

isJsonScalar("a"); // => true
isJsonScalar(null); // => true
isJsonScalar({}); // => false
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

The first guard; fixes the input domain.

### rest

...`Rest`

Any number of further guards over that same domain.

## Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `A` & (`B` \| [`OutUnion`](../namespaces/Refinement/type-aliases/OutUnion)\<`Rest`\>)\>

A guard proving the union of what any of them prove.

## See

 - [or](./or)
 - [someOf](../functions/someOf)
 - [allOf](./allOf)

## Since

0.2.0
