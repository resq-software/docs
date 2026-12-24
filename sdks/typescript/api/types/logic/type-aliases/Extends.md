# Type Alias: Extends\<A, B\>

> **Extends**\<`A`, `B`\> = \[`A`\] *extends* \[`B`\] ? `true` : `false`

Defined in: [packages/types/src/logic.ts:546](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L546)

Non-distributive assignability — is `A` assignable to `B`, asked of the type as
a whole?

**When to use**

Use for roughly nine assignability questions out of ten. A union is tested as a
whole rather than member by member, so the result is always a definite `true`
or `false` and never a mushy `boolean`.

**Details**

`Extends<never, B>` is `true` for every `B`, because `never` is assignable to
everything — the tuple wrapping preserves that rather than collapsing to
`never` the way the distributive form does.

**Example** (Testing a union as a whole)

```ts doctest
import type { Extends } from "@resq-systems/types/logic";

const wholeUnionIsString: Extends<"a" | "b", string> = true;
const widenedIsNotLiteral: Extends<string, "a"> = false;
// The union as a whole is not a string, and the answer is definite.
const mixedUnion: Extends<"a" | 1, string> = false;
```

## Type Parameters

### A

`A`

The candidate type.

### B

`B`

The target type.

## See

 - [ExtendsDistributive](./ExtendsDistributive) when you want the per-member answer.
 - [IsSubtypeOf](./IsSubtypeOf)

## Since

0.2.0
