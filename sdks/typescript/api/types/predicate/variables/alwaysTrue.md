# Variable: alwaysTrue

> `const` **alwaysTrue**: [`Predicate`](../type-aliases/Predicate)\<`unknown`\>

Defined in: [packages/types/src/predicate.ts:1723](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1723)

The predicate that always passes.

**When to use**

Use it as the identity element for [allOf](./allOf) folds and as the neutral value
for an optional configuration slot: `options.filter ?? alwaysTrue`.

**Details**

A single non-generic constant is enough because [Predicate](../type-aliases/Predicate) is
contravariant: this value is assignable to `Predicate<string>` and every other
instantiation.

**Example** (Defaulting an optional filter)

```ts doctest
import { alwaysTrue, type Predicate } from "@resq-systems/types/predicate";

const options: { readonly filter?: Predicate<string> } = {};
const filter: Predicate<string> = options.filter ?? alwaysTrue;

filter("anything"); // => true
```

## See

 - [alwaysFalse](./alwaysFalse)
 - [allOf](./allOf)

## Since

0.2.0
