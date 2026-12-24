# Variable: mapFail

> `const` **mapFail**: \<`Input`, `Pass`, `Fail`, `Out`\>(`self`, `f`) =&gt; [`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Out`\>

Defined in: [packages/types/src/filter.ts:533](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L533)

Transform the reject branch, leaving the accept branch untouched.

**When to use**

Use it as the bridge from a raw rejection payload to a structured error. A
filter built by [fromPredicate](../functions/fromPredicate) rejects with the offending value itself;
`mapFail` is how that becomes a `NarrowError` carrying a message, an
`expected` description, and a path.

**Details**

`f` runs only on values the filter rejected. The accept branch is forwarded by
reference rather than reallocated.

This is also what makes `parse` from `@resq-systems/types/narrow` legible as a
special case: `parse(value, guard, message, expected)` produces exactly what
`mapFail(fromPredicate(guard), (input) => new NarrowError(message, { value: input, expected }))(value)`
produces. The two are pinned to each other by a table test rather than by a
shared implementation — `./narrow` must never import from here, so the edge
runs one way, and a shared body would not have caught drift in the default
message wording anyway.

**Gotchas**

Data-first only, for the same reason as [mapPass](./mapPass).

**Example** (Rejection payload to structured error)

```ts doctest
import { fromPredicate, mapFail } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";
import { NarrowError } from "@resq-systems/types/narrow";

const asString = mapFail(
  fromPredicate(isString),
  (input) => new NarrowError("Expected string", { value: input, expected: "string" }),
);

const result = asString(42);
const reason = result.ok ? "accepted" : result.error.message; // => "Expected string"
const offending = result.ok ? undefined : result.error.value; // => 42
```

## Type Parameters

### Input

`Input`

What the filter accepts.

### Pass

`Pass`

The accept-branch value, carried through unchanged.

### Fail

`Fail`

The original reject-branch payload.

### Out

`Out`

The new reject-branch payload.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

The filter to adapt.

### f

(`fail`) =&gt; `Out`

Applied to the rejection payload.

## Returns

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Out`\>

A filter with the same decision and a new fail type.

## See

 - [mapPass](./mapPass)
 - [Filter](../type-aliases/Filter) — on why the slot is named `error`.

## Since

0.2.0
