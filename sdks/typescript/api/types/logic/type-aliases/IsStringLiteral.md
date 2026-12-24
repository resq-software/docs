# Type Alias: IsStringLiteral\<S\>

> **IsStringLiteral**\<`S`\> = [`If`](./If)\<[`Or`](./Or)\<[`IsAny`](../../testing/type-aliases/IsAny)\<`S`\>, [`IsNever`](../../testing/type-aliases/IsNever)\<`S`\>\>, `false`, \[`S`\] *extends* \[infer Narrowed\] ? `EmptyShape` *extends* `Record`\<`Narrowed`, `never`\> ? `false` : `true` : `false`\>

Defined in: [packages/types/src/logic.ts:772](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L772)

`true` when `S` is a string *literal* type (or a union of them) rather than the
widened `string`.

**When to use**

Use to branch a mapped or template-literal type on whether the caller passed a
concrete key, and to reject the widened `string` before it silently produces an
index signature.

**Details**

Implemented with the index-signature probe — "does a shape keyed by `S` require
any key at all?" — instead of the naive bidirectional-`extends` check. `any`
and `never` are `false`.

**Gotchas**

The naive version reports `true` for `Uppercase<string>` and for template
patterns like `` `on${string}` ``, because neither is assignable back from
`string` even though both describe infinitely many values. Those are **not**
literals and are reported as such here — a deliberate divergence from several
ecosystem implementations carrying the same name.

**Example** (Telling a literal from a pattern)

```ts doctest
import type { IsStringLiteral } from "@resq-systems/types/logic";

const literal: IsStringLiteral<"a"> = true;
const unionOfLiterals: IsStringLiteral<"a" | "b"> = true;
const widened: IsStringLiteral<string> = false;
// A pattern, not a literal — the case the naive check gets wrong.
const pattern: IsStringLiteral<`on${string}`> = false;
```

## Type Parameters

### S

`S`

The type to interrogate.

## See

 - [IsLiteral](./IsLiteral)
 - [IsNumericLiteral](./IsNumericLiteral)

## Since

0.2.0
