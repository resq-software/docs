# Function: ensureDefined()

> **ensureDefined**\<`A`\>(`value`, `message?`): `Exclude`\<`A`, `null` \| `undefined`\>

Defined in: [packages/types/src/narrow.ts:552](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L552)

Expression-position non-nullish check: return the value, or throw a
[NarrowError](../classes/NarrowError).

**When to use**

Use wherever you would otherwise reach for the `!` operator — after a
`Map.get`, an array index under `noUncheckedIndexedAccess`, or an optional
chain — when the absent case is a bug rather than expected traffic.

**Details**

The honest replacement for `!`, which asserts without checking, and for
[assertExists](./assertExists), which throws a bare `Error` with no structured context.

Uses `Exclude<A, null | undefined>` rather than `NonNullable<A>` to match
`isNonNullish`'s behavior — the two differ when `A` is `unknown`.

**Example** (Replacing a non-null assertion after a cache read)

```ts doctest
import { ensureDefined } from "@resq-systems/types/narrow";

const cache = new Map<string, { readonly name: string }>([["u1", { name: "ada" }]]);

// The bound type is the record, not `record | undefined` — and it checked.
const user = ensureDefined(cache.get("u1"), "no cached user for u1");
const name = user.name; // => "ada"
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### value

`A`

The possibly-nullish value.

### message?

`string`

Optional message for the thrown error.

## Returns

`Exclude`\<`A`, `null` \| `undefined`\>

`value` with `null` and `undefined` excluded.

## Throws

When `value` is `null` or `undefined`.

## See

 - [assertNonNullish](./assertNonNullish) — the statement-position form.
 - [assertExists](./assertExists) — the back-compat form, which throws a plain `Error`.

## Since

0.2.0
