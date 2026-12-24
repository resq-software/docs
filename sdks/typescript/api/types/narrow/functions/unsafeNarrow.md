# Function: unsafeNarrow()

> **unsafeNarrow**\<`B`\>(`value`): `B`

Defined in: [packages/types/src/narrow.ts:808](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L808)

Retype a value with **no runtime check whatsoever**.

**When to use**

Use only at a boundary already validated by other means — an Effect schema
decode, a database column contract, a checksum — where re-validating would be
pure cost. Reach for [ensure](./ensure) first.

**Details**

The deliberate escape hatch, and the point is that it is greppable: one named,
documented, searchable hole beats `as` casts scattered across a codebase where
no tool can tell an intentional bypass from a lazy one. Mirrors `unsafeBrand`'s
naming for exactly that reason.

**Gotchas**

Nothing here can fail, so nothing here can warn you. A wrong type argument
propagates as fact through every downstream inference.

**Example** (Trusting a driver that already guarantees the row shape)

```ts doctest
import { unsafeNarrow } from "@resq-systems/types/narrow";

interface UserRow {
  readonly id: string;
}

const rows = unsafeNarrow<readonly UserRow[]>([{ id: "u1" }]);
const first = rows[0]?.id; // => "u1"
```

## Type Parameters

### B

`B`

The type to claim.

## Parameters

### value

`unknown`

The unchecked value.

## Returns

`B`

`value`, typed as `B`.

## See

[ensure](./ensure) — the checked form.

## Since

0.2.0
