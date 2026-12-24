# ~~Function: assert()~~

> **assert**(`value`, `message?`): `asserts value`

Defined in: [packages/types/src/narrow.ts:1156](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L1156)

Assert that a value is truthy. Behavior-compatible with
`@resq-systems/helpers`' `assert`.

**When to use**

Use only while migrating a call site off `@resq-systems/helpers`. New code
should prefer [invariant](./invariant), which is the same shape with a structured
error.

**Details**

The helpers behavior is preserved exactly so the migration is a pure
re-export: the message is `message || "Assertion Error"` with `||` semantics,
so an empty-string message still falls back, and the test is falsy rather than
nullish.

**Gotchas**

It throws a **plain `Error`**, not a [NarrowError](../classes/NarrowError) — a subclass would
change `err.name` and break any existing `instanceof` or `name` check in the
code being migrated. So [isNarrowError](../variables/isNarrowError) returns `false` for everything
this function throws, and none of the structured context (`value`, `expected`,
`path`) is available.

**Example** (Migrating a truthiness check)

```ts doctest
import { assert } from "@resq-systems/types/narrow";

const session: { readonly userId: string } | undefined = { userId: "u1" };

assert(session, "no session");
const userId = session.userId; // => "u1"
```

## Parameters

### value

`unknown`

The value that must be truthy.

### message?

`string`

Optional message. An empty string falls back to the default.

## Returns

`asserts value`

## Throws

When `value` is falsy.

## See

[invariant](./invariant) — the same shape with a [NarrowError](../classes/NarrowError).

## Since

0.2.0

## Deprecated

Migration shim for `@resq-systems/helpers`. Unlike every other
  assertion in this module it throws a plain `Error`, not a
  [NarrowError](../classes/NarrowError), so `isNarrowError` returns `false` for it and a
  structured `catch` branch silently never runs. Use [invariant](./invariant), which
  has the same signature and throws a [NarrowError](../classes/NarrowError). Reachable only via
  the `@resq-systems/types/narrow` subpath, never the package barrel.
