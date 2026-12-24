# Variable: allOf

> `const` **allOf**: \<`A`, `B`, `Rest`\>(`first`, ...`rest`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `A` & `B` & [`OutIntersection`](../namespaces/Refinement/type-aliases/OutIntersection)\<`Rest`\>\>

Defined in: [packages/types/src/predicate.ts:1179](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1179)

Variadic [and](./and) — passes only when every guard passes, intersecting all of
their proofs.

**When to use**

Use it when three or more conditions apply to the same value and every proof
matters. For exactly two, [and](./and) reads better and composes in a `pipe`.

**Details**

The first guard is a separate parameter on purpose. A pure `(...guards: Gs)`
signature has no inference site for `A` — it appears only inside the *constraint*
of `Gs` — so `A` silently resolves to `unknown` and the combinator rejects every
guard over a narrower domain. Splitting `first` out gives `A` a real inference
site, and requiring at least one guard kills the degenerate "intersection of
nothing" case for free.

Variadic, so it is structurally ineligible for a data-last form: with no fixed
arity there is nothing to dispatch on, and `allOf(p, q, r)` would silently drop
`r`.

**Example** (Requiring two shapes at once)

```ts doctest
import { allOf, structOf } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

const isConfig = allOf(structOf({ host: isString }), structOf({ port: isNumber }));

isConfig({ host: "localhost", port: 80 }); // => true
isConfig({ host: "localhost" }); // => false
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

[`Refinement`](../type-aliases/Refinement)\<`A`, `A` & `B` & [`OutIntersection`](../namespaces/Refinement/type-aliases/OutIntersection)\<`Rest`\>\>

A guard proving everything all of them prove.

## See

 - [and](./and)
 - [everyOf](../functions/everyOf)
 - [anyOf](./anyOf)

## Since

0.2.0
