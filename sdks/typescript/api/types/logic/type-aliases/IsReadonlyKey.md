# Type Alias: IsReadonlyKey\<T, K\>

> **IsReadonlyKey**\<`T`, `K`\> = [`IsEqual`](./IsEqual)\<`{ [P in K]: T[P] }`, `{ readonly [P in K]: T[P] }`\>

Defined in: [packages/types/src/logic.ts:1128](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L1128)

`true` when the property `K` of `T` is declared `readonly`.

**When to use**

Use to assert that a mapped type preserved (or added, or stripped) the
`readonly` modifier, which no `extends` check can see.

**Details**

Assignability ignores `readonly` entirely — `{ readonly a: 1 }` and `{ a: 1 }`
are mutually assignable — so an `extends` check cannot see it. The homomorphic
mapped type in the implementation preserves the source modifier, and
[IsEqual](./IsEqual) *does* detect the difference, which makes this the only
reliable way to ask.

**Gotchas**

Passing a union of keys asks an all-or-nothing question: the result is `true`
only when *every* named key is `readonly`.

**Example** (Detecting a preserved modifier)

```ts doctest
import type { IsReadonlyKey } from "@resq-systems/types/logic";

const frozen: IsReadonlyKey<{ readonly a: 1 }, "a"> = true;
const mutable: IsReadonlyKey<{ a: 1 }, "a"> = false;
// A union of keys is all-or-nothing.
const mixed: IsReadonlyKey<{ readonly a: 1; b: 2 }, "a" | "b"> = false;
```

## Type Parameters

### T

`T`

The object type.

### K

`K` *extends* keyof `T`

A key of `T`.

## See

 - [IsOptionalKey](./IsOptionalKey)
 - [IsEqual](./IsEqual)

## Since

0.2.0
