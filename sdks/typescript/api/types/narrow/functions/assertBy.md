# Function: assertBy()

> **assertBy**\<`A`, `B`\>(`value`, `guard`, `message?`): `asserts value is B`

Defined in: [packages/types/src/narrow.ts:857](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L857)

Turn any guard into an assertion: throws a [NarrowError](../classes/NarrowError) when the guard
rejects, and narrows `value` in the calling scope when it does not.

**When to use**

Use when there is no value to bind — the subject is already in a `const` or a
parameter and you only want to widen what the compiler knows about it. Prefer
[ensure](./ensure) whenever you can use a return value.

**Details**

Declared as a `function` (never an arrow const) so the *definition* side can
never lose the assertion signature; see [Assertion](../type-aliases/Assertion) for the TS2775 rule
this dodges. [ensure](./ensure) is immune to that rule by construction, which is
why it, not this, is the primary API.

**Example** (Narrowing a config object in statement position)

```ts doctest
import { isPlainObject } from "@resq-systems/types/guards";
import { assertBy } from "@resq-systems/types/narrow";

const config: unknown = { port: 8080 };

assertBy(config, isPlainObject, "config must be an object");
const port = config["port"]; // => 8080
```

## Type Parameters

### A

`A`

The input (wide) type.

### B

`B`

The narrowed type.

## Parameters

### value

`A`

The value to check.

### guard

[`Refinement`](../../predicate/type-aliases/Refinement)\<`A`, `B`\>

The refinement that decides.

### message?

`string`

Optional message for the thrown error.

## Returns

`asserts value is B`

## Throws

When `guard(value)` is `false`.

## See

 - [ensure](./ensure) — the value-returning form, and the one to prefer.
 - [assertGuard](./assertGuard) — when you want a reusable assertion.

## Since

0.2.0
