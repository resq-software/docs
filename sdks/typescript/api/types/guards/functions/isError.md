# Function: isError()

> **isError**(`value`): `value is Error`

Defined in: [packages/types/src/guards.ts:1657](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1657)

Narrow `unknown` to `Error`.

**When to use**

Use in every `catch` block. Under `useUnknownInCatchVariables` — which strict
mode turns on — a `catch` binding is `unknown`, making this the
highest-traffic guard in every error path in the codebase.

**Details**

The check is `instanceof` **or** species tag: the former catches subclasses
whose author overrode `Symbol.toStringTag` (and a `DOMException`, which tags
itself `[object DOMException]`), the latter catches errors from other realms.

Unlike every other tag-based guard here, `Error` exposes no accessor to probe
for an internal slot, so the tag arm is confirmed with the one thing every real
error has and the documented `catch` idiom actually reads: a string `message`.
That rejects the bare `{ [Symbol.toStringTag]: "Error" }` decoy, which would
otherwise narrow and then log `undefined` in place of the real cause.

**Example** (Logging a cause without losing it)

```ts doctest
import { isError } from "@resq-systems/types/guards";

const describeCause = (cause: unknown): string =>
	isError(cause) ? cause.message : String(cause);

describeCause(new TypeError("bad input")); // => "bad input"
describeCause("boom"); // => "boom"
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Error`

`true` when `value` is an `Error`, an `Error` subclass, or a
  cross-realm error with a string `message`.

## See

[isInstanceOf](./isInstanceOf)

## Since

0.2.0
