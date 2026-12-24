# ~~Function: assertExists()~~

> **assertExists**\<`T`\>(`value`, `message?`): `NonNullable`\<`T`\>

Defined in: packages/types/lib/narrow.d.ts:1008

Return a value, throwing when it is `null` or `undefined`. Behavior-compatible
with `@resq-systems/helpers`' `assertExists`.

**When to use**

Use only while migrating a call site off `@resq-systems/helpers`. New code
should prefer ensureDefined, which throws a NarrowError
carrying the offending value.

**Details**

The helpers behavior is preserved exactly: the loose `value == null` test (so
`0`, `""`, and `false` pass), the message `message ?? "value must be defined"`
with `??` semantics, and a `NonNullable<T>` return.

Declaring it as a real generic `function` also fixes a quirk of the helpers
version, whose `omitFromStackTrace` wrapper collapsed the inferred generic —
strictly an improvement, and one no caller can observe as a break.

**Gotchas**

Despite the `assert` prefix it is **not** an `asserts` signature: it *returns*
`NonNullable<T>` and narrows nothing at the call site, which is why it is filed
under refinements rather than assertions. TS2775 is therefore irrelevant to it —
but so is calling it as a bare statement, which checks the value and then
discards the only thing it produced.

It also throws a **plain `Error`**, not a NarrowError, for the same
back-compat reason as [assert](./assert): a subclass would change `err.name`. So
isNarrowError does not recognize its failures either.

**Example** (Reading a config value, and the falsy-but-present case)

```ts doctest
import { assertExists } from "@resq-systems/types/narrow";

const config: { readonly port?: number; readonly retries?: number } = {
  port: 8080,
  retries: 0,
};

const port = assertExists(config.port); // => 8080
const retries = assertExists(config.retries); // => 0
```

## Type Parameters

### T

`T`

The input type.

## Parameters

### value

`T`

The possibly-nullish value.

### message?

`string`

Optional message for the thrown error.

## Returns

`NonNullable`\<`T`\>

`value` as `NonNullable<T>`.

## Throws

When `value` is `null` or `undefined`.

## See

 - ensureDefined — the structured form.
 - assertNonNullish — the true `asserts` form.

## Since

0.2.0

## Deprecated

Migration shim for `@resq-systems/helpers`. It throws a plain
  `Error` rather than a NarrowError, so `isNarrowError` does not
  recognize it. Use ensureDefined, which returns the value the same
  way and throws a NarrowError. Reachable only via the
  `@resq-systems/types/narrow` subpath, never the package barrel.
