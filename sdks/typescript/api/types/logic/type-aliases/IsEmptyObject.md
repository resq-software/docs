# Type Alias: IsEmptyObject\<T\>

> **IsEmptyObject**\<`T`\> = \[keyof `T`\] *extends* \[`never`\] ? `true` : `false`

Defined in: [packages/types/src/logic.ts:1170](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L1170)

`true` when `T` has no keys at all.

**When to use**

Use to detect the degenerate result of a filtering mapped type — a `Pick` or
`Omit` that removed everything — before handing it to code that assumes at
least one key.

**Details**

Named `IsEmptyObject` because `collection.ts` already owns `IsEmpty` for
tuples; the two answer different questions over different domains and must not
share a name in a package with a flat barrel.

**Gotchas**

`Record<string, never>` is correctly **not** empty — it carries a string index
signature, so `keyof` is not `never` and a value of that type may legitimately
be indexed.

**Example** (Detecting a filtered-to-nothing shape)

```ts doctest
import type { IsEmptyObject } from "@resq-systems/types/logic";

const empty: IsEmptyObject<Record<never, never>> = true;
const populated: IsEmptyObject<{ a: 1 }> = false;
// An index signature means `keyof` is not `never`.
const indexed: IsEmptyObject<Record<string, never>> = false;
```

## Type Parameters

### T

`T`

The type to interrogate.

## See

[IsPlainObject](./IsPlainObject)

## Since

0.2.0
