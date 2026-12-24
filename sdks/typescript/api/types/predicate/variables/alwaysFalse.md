# Variable: alwaysFalse

> `const` **alwaysFalse**: [`Predicate`](../type-aliases/Predicate)\<`unknown`\>

Defined in: [packages/types/src/predicate.ts:1753](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1753)

The predicate that never passes.

**When to use**

Use it as the identity element for [anyOf](./anyOf) folds and as an explicit
deny-all default.

**Details**

The dual of [alwaysTrue](./alwaysTrue), and assignable at any input type for the same
contravariance reason.

**Example** (An explicit deny-all)

```ts doctest
import { alwaysFalse, type Predicate } from "@resq-systems/types/predicate";

const denyAll: Predicate<string> = alwaysFalse;

denyAll("anything"); // => false
```

## See

 - [alwaysTrue](./alwaysTrue)
 - [anyOf](./anyOf)

## Since

0.2.0
