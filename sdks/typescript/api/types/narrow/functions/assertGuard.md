# Function: assertGuard()

> **assertGuard**\<`A`, `B`\>(`guard`, `message?`): [`Assertion`](../type-aliases/Assertion)\<`A`, `B`\>

Defined in: [packages/types/src/narrow.ts:1088](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L1088)

Build a reusable assertion from a guard.

**When to use**

Use when the same guard is asserted in many places and you want one named
assertion with one message, instead of repeating [assertBy](./assertBy) with the same
two arguments everywhere.

**Details**

Filed under constructors, not assertions: it does not assert anything itself —
it *returns* an [Assertion](../type-aliases/Assertion) built from something that is not one.

**Gotchas**

**Read this before using it.** TypeScript applies assertion-signature
narrowing only when every name in the call target chain carries an explicit
type annotation (error TS2775, *"Assertions require every name in the call
target to be declared with an explicit type annotation"*). The value this
function returns is stored in a `const`, so **the `const` must be annotated**
with [Assertion](../type-aliases/Assertion) — otherwise the call site is itself an error and, once
suppressed, narrows nothing. Worse, the failure appears in consumer code, so a
green CI here proves nothing about it.

**Example** (The annotation that makes it work)

```ts doctest
import { isString } from "@resq-systems/types/guards";
import { type Assertion, assertGuard } from "@resq-systems/types/narrow";

const assertString: Assertion<unknown, string> = assertGuard(isString);

const raw: unknown = "hello";
assertString(raw);
const length = raw.length; // => 5
```

**Example** (The mistake this doc exists to prevent)

```ts doctest
import { isString } from "@resq-systems/types/guards";
import { assertGuard } from "@resq-systems/types/narrow";

const broken = assertGuard(isString); // ✗ un-annotated const
const raw: unknown = "hello";

// @ts-expect-error TS2775 — assertions require every name in the call target
// to be declared with an explicit type annotation.
broken(raw);

// The check ran, but `raw` was never narrowed: `raw.length` here is an error.
const kind = typeof raw; // => "string"
```

## Type Parameters

### A

`A`

The input (wide) type.

### B

`B`

The narrowed type.

## Parameters

### guard

[`Refinement`](../../predicate/type-aliases/Refinement)\<`A`, `B`\>

The refinement that decides.

### message?

`string`

Optional message for every failure of this assertion.

## Returns

[`Assertion`](../type-aliases/Assertion)\<`A`, `B`\>

An [Assertion](../type-aliases/Assertion) that throws a [NarrowError](../classes/NarrowError) on rejection.

## See

 - [Assertion](../type-aliases/Assertion)
 - [ensure](./ensure) — no annotation required, because it returns a value.

## Since

0.2.0
