# Function: assertDefined()

> **assertDefined**\<`A`\>(`value`, `message?`): `asserts value is Exclude<A, undefined>`

Defined in: [packages/types/src/narrow.ts:907](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L907)

Assert that a value is not `undefined`, keeping `null` — the exact mirror of
`isDefined`.

**When to use**

Use where `undefined` means "absent" but `null` is a legitimate stored value:
right after a `Map.get`, an array index under `noUncheckedIndexedAccess`, or an
optional chain.

**Details**

This is the highest-traffic assertion in application code, and the narrowing is
`Exclude<A, undefined>` — `null` survives. Use [assertNonNullish](./assertNonNullish) when
both must go.

**Example** (Popping a queue that must not be empty)

```ts doctest
import { assertDefined } from "@resq-systems/types/narrow";

const queue: readonly string[] = ["build", "test"];

const first = queue[0];
assertDefined(first, "queue was empty");
const stage = first.toUpperCase(); // => "BUILD"
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### value

`A`

The value to check.

### message?

`string`

Optional message for the thrown error.

## Returns

`asserts value is Exclude<A, undefined>`

## Throws

When `value` is `undefined`.

## See

 - [assertNonNullish](./assertNonNullish) — when `null` must go too.
 - [ensureDefined](./ensureDefined) — the value-returning form.

## Since

0.2.0
