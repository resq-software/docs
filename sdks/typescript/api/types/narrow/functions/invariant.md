# Function: invariant()

> **invariant**(`condition`, `message?`): `asserts condition`

Defined in: [packages/types/src/narrow.ts:1014](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L1014)

Assert an arbitrary condition.

**When to use**

Use for the checks no guard can express — a range, a relationship between two
bindings, a state-machine precondition — and whenever you want the *expression
you wrote* narrowed rather than some other binding.

**Details**

Because the signature is `asserts condition` with no `is`, TypeScript narrows
**the expression you passed** — something the guard-based assertions
structurally cannot do:

```ts
invariant(x !== null); // narrows x, not some other binding
```

The `tiny-invariant` pattern with zero dependencies and a structured error.

**Gotchas**

The check is falsy, not nullish: `invariant(0)` and `invariant("")` both throw.

**Example** (Guarding an index and its lookup in one function)

```ts doctest
import { invariant } from "@resq-systems/types/narrow";

function at(items: readonly string[], index: number): string {
  invariant(index >= 0 && index < items.length, "index out of range");
  const item = items[index];
  invariant(item !== undefined);
  return item; // ✓ `string`, not `string | undefined`
}

const second = at(["a", "b"], 1); // => "b"
```

## Parameters

### condition

`unknown`

The condition that must hold.

### message?

`string`

Optional message for the thrown error.

## Returns

`asserts condition`

## Throws

When `condition` is falsy.

## See

 - [assert](./assert) — the back-compat form, which throws a plain `Error`.
 - [assertBy](./assertBy) — when a guard already expresses the check.

## Since

0.2.0
