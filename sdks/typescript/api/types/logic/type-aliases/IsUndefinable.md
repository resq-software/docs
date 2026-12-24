# Type Alias: IsUndefinable\<T\>

> **IsUndefinable**\<`T`\> = [`If`](./If)\<[`IsAny`](../../testing/type-aliases/IsAny)\<`T`\>, `true`, \[`Extract`\<`T`, `undefined`\>\] *extends* \[`never`\] ? `false` : `true`\>

Defined in: [packages/types/src/logic.ts:1043](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L1043)

`true` when `T` includes `undefined`.

**When to use**

Use when asking whether a *value* may be `undefined`. Use [IsOptionalKey](./IsOptionalKey)
when asking whether a *property* may be omitted — a different question that the
ecosystem name for this operator actively confuses.

**Details**

Renamed from the ecosystem's `IsOptional`, which is misleading: it means "this
type includes `undefined`", not "this property is optional". Those are
different facts, especially under `exactOptionalPropertyTypes`, and
[IsOptionalKey](./IsOptionalKey) answers the other one. Fixing a bad upstream name is
worth the divergence. `any` is `true`.

**Example** (Asking about the value, not the key)

```ts doctest
import type { IsUndefinable } from "@resq-systems/types/logic";

const undefinable: IsUndefinable<string | undefined> = true;
const nullable: IsUndefinable<string | null> = false;
```

## Type Parameters

### T

`T`

The type to interrogate.

## See

 - [IsNullable](./IsNullable)
 - [IsOptionalKey](./IsOptionalKey)

## Since

0.2.0
