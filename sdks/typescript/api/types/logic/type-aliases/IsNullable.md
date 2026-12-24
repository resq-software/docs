# Type Alias: IsNullable\<T\>

> **IsNullable**\<`T`\> = [`If`](./If)\<[`IsAny`](../../testing/type-aliases/IsAny)\<`T`\>, `true`, \[`Extract`\<`T`, `null`\>\] *extends* \[`never`\] ? `false` : `true`\>

Defined in: [packages/types/src/logic.ts:1009](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L1009)

`true` when `T` includes `null`.

**When to use**

Use when the question is specifically about `null` — an absent database column,
a cleared reference — and [IsUndefinable](./IsUndefinable) when it is about `undefined`.

**Details**

**Only** `null` — a type that includes `undefined` but not `null` is not
nullable by this definition. That asymmetry is deliberate and is why
[IsUndefinable](./IsUndefinable) exists beside it: the two describe different failure
modes, and conflating them is how a `??` lands in the wrong place. `any` is
`true`, since `any` includes everything.

**Example** (Distinguishing null from undefined)

```ts doctest
import type { IsNullable } from "@resq-systems/types/logic";

const nullable: IsNullable<string | null> = true;
// Not nullable by this definition — see IsUndefinable.
const undefinable: IsNullable<string | undefined> = false;
```

## Type Parameters

### T

`T`

The type to interrogate.

## See

[IsUndefinable](./IsUndefinable)

## Since

0.2.0
