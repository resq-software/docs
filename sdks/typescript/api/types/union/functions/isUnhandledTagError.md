# Function: isUnhandledTagError()

> **isUnhandledTagError**(`value`): `value is UnhandledTagError`

Defined in: [packages/types/src/union.ts:1002](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L1002)

Narrow an `unknown` caught value to [UnhandledTagError](../classes/UnhandledTagError).

**When to use**

Use in a `catch` clause that must separate "the data carried a variant we do
not handle" — usually worth an alert, since it means a producer shipped ahead
of a consumer — from an ordinary validation failure.

**Details**

Checks `instanceof` first, then falls back to a structural test so an instance
that crossed a realm boundary (a worker message, a `vm` context, a bundle that
ended up with two copies of this module) is still recognised.

The fallback deliberately does **not** gate on `instanceof Error`: an `Error`
built in another realm is an instance of *that* realm's `Error` intrinsic, so
the one check most likely to fail cross-realm cannot be the one guarding the
cross-realm path. It duck-types on `name`, a string `message`, and the two own
fields this class adds — which is enough to reject both a plain object that
merely borrows the name and an error that borrows the name without the fields.
This mirrors `isNarrowError` in `@resq-systems/types/narrow`.

**Example** (Separating tag drift from ordinary failures)

```ts doctest
import { isUnhandledTagError, UnhandledTagError } from "@resq-systems/types/union";

const caught: unknown = new UnhandledTagError("triangle", "kind");

const seen = isUnhandledTagError(caught) ? String(caught.tag) : "other";
seen; // => "triangle"

isUnhandledTagError(new Error("boom")); // => false
```

## Parameters

### value

`unknown`

The caught value.

## Returns

`value is UnhandledTagError`

`true` when `value` is an [UnhandledTagError](../classes/UnhandledTagError).

## See

[UnhandledTagError](../classes/UnhandledTagError)

## Since

0.2.0
