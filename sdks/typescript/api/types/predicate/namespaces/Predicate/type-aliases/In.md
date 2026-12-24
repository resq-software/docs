# Type Alias: In\<P\>

> **In**\<`P`\> = `P` *extends* [`Predicate`](../../../type-aliases/Predicate)\<infer A\> ? `A` : `never`

Defined in: [packages/types/src/predicate.ts:239](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L239)

Extract what a non-narrowing [Predicate](../../../type-aliases/Predicate) accepts.

**When to use**

Use it to key a registry on the domain a rule applies to, or to assert at
compile time that a predicate is applicable before wiring it into a dispatch
table.

**Details**

Two extractors exist because the two shapes are genuinely different types:
[Refinement.In](../../Refinement/type-aliases/In) resolves to `never` for a plain predicate, since there
is no `is` clause for its pattern to match. This one is distributive, so a
union of predicates yields the union of their inputs.

**Example** (Reading a predicate's domain back out)

```ts doctest
import { type Predicate } from "@resq-systems/types/predicate";

type A = Predicate.In<Predicate<string>>;

const witness: A = "value";
```

## Type Parameters

### P

`P` *extends* [`Any`](./Any)

The predicate to inspect.

## See

[Refinement.In](../../Refinement/type-aliases/In)

## Since

0.2.0
