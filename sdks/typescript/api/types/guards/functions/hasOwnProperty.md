# ~~Function: hasOwnProperty()~~

> **hasOwnProperty**(`obj`, `key`): `boolean`

Defined in: [packages/types/src/guards.ts:2025](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2025)

Report whether `obj` owns `key` directly.

**When to use**

Use only to keep an existing `@resq-systems/helpers` call site compiling.
Superseded by [hasOwn](./hasOwn), which is identical at runtime and narrows its
argument; prefer that in new code.

**Details**

Migrated verbatim from `@resq-systems/helpers`, which re-exports it publicly:
exact name, exact `(obj: object, key: string) => boolean` signature, exact
`Object.hasOwn` delegation, and the exact non-narrowing `boolean` return. (The
original's JSDoc claimed `Object.prototype.hasOwnProperty.call`; the code never
did that, and it is the code we are bound to preserve.)

**Gotchas**

This is the **only** export in this module that does not narrow — its return
type is plain `boolean`, not `obj is Record<…>`. Writing
`if (hasOwnProperty(config, "retries")) config.retries` is still a compile
error, and that surprise is exactly why [hasOwn](./hasOwn) exists.

**Example** (True, but proving nothing to the compiler)

```ts doctest
import { hasOwnProperty } from "@resq-systems/types/guards";

hasOwnProperty({ a: 1 }, "a"); // => true
hasOwnProperty({}, "toString"); // => false
```

## Parameters

### obj

`object`

The object to inspect.

### key

`string`

The key to look for.

## Returns

`boolean`

`true` when `obj` owns `key` directly.

## See

[hasOwn](./hasOwn)

## Since

0.2.0

## Deprecated

Migration shim for `@resq-systems/helpers`. It is the only export
  in this module that does not narrow, so `if (hasOwnProperty(config, "k"))
  config.k` is still a compile error. Use [hasOwn](./hasOwn), which is identical
  at runtime and narrows. Reachable only via the
  `@resq-systems/types/guards` subpath, never the package barrel.
