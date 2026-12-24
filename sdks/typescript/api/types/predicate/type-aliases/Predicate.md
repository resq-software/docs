# Type Alias: Predicate\<A\>

> **Predicate**\<`A`\> = (`value`) =&gt; `boolean`

Defined in: [packages/types/src/predicate.ts:161](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L161)

A boolean test over a value. The root abstraction of this module: everything
else either produces one, consumes one, or upgrades one into a
[Refinement](./Refinement).

**When to use**

Use it as the parameter type wherever a function takes "a rule about a value" —
a filter, a validation step, a policy hook — and as the return type of any
combinator whose result cannot honestly narrow.

**Details**

`Predicate<unknown>` is assignable to `Predicate<string>` — which is what lets
[alwaysTrue](../variables/alwaysTrue), and any predicate written against `unknown`, be reused at a
narrower input type without a cast. That follows from a call signature being
measured contravariantly in its parameter and holds with or without the
explicit `in`.

The annotation is kept for two reasons:

1. It is a **checked assertion** that the variance can never silently flip as
   the interface evolves — adding an `A` in output position becomes an error
   here rather than a surprise at a distant call site.
2. It lets the checker skip structural variance measurement, which matters for
   a type instantiated as heavily as this one.

Biome's `useShorthandFunctionType` offers to rewrite this into a type alias.
The rewrite is *declined*, not suppressed — it reports as an info and does not
gate `biome check` — and the reason is house style, not a compiler constraint:
the interface-plus-`declare namespace` pairing is the shape every namespaced
export in this module uses. Do not record a stronger reason than that. As of
TypeScript 6.0 a type alias also accepts and enforces the `in`/`out`
annotations, also coexists with a same-named `declare namespace`, and Biome's
own autofix preserves the annotations — all three verified against this repo's
pinned compiler, so none of them is an argument for either form.

**Gotchas**

A `Predicate` promises nothing about the *type* of what it accepted. Two
predicates that both answered `true` cannot be intersected into a proof — that
is what [Refinement](./Refinement) is for.

**Example** (Reusing an `unknown` predicate at a narrower input type)

```ts doctest
import { alwaysTrue, type Predicate } from "@resq-systems/types/predicate";

const isShort: Predicate<string> = (value) => value.length < 10;
const anything: Predicate<string> = alwaysTrue;

isShort("hello"); // => true
anything("hello"); // => true
```

## Type Parameters

### A

`A`

The input type the predicate accepts.

## Parameters

### value

`A`

## Returns

`boolean`

## See

 - [Refinement](./Refinement)
 - [TypeGuard](./TypeGuard)

## Since

0.2.0
