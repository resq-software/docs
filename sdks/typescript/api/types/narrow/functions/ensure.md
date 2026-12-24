# Function: ensure()

> **ensure**\<`A`, `B`\>(`value`, `guard`, `message?`, `expected?`): `B`

Defined in: [packages/types/src/narrow.ts:497](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L497)

Narrow a value through a guard and **return it**, throwing a
[NarrowError](../classes/NarrowError) when the guard rejects.

**When to use**

Use as the default way to turn a guard into control flow. Reach for an
`asserts` function only when there is no value to bind — this is the primary
API of the module and the one to teach first.

**Details**

It returns rather than asserts, and that is the whole design. An
`asserts value is T` signature makes TypeScript discard the narrowing at the
call site unless *every* name in the call target chain carries an explicit
type annotation (TS2775) — a constraint that is satisfied inside this package
and routinely violated in consumer code, so the failure lands on someone whose
CI you do not run. A value-returning narrower cannot trip that rule at all, it
works in expression position where a statement assertion cannot go, and it
composes into pipelines and `.map` callbacks.

[parse](./parse) takes **identical parameters in the same order**, so swapping one
for the other changes the control flow and nothing else: `ensure` throws where
`parse` returns `{ ok: false, error }`, and both produce an identically-shaped
[NarrowError](../classes/NarrowError) from the same `message`/`expected` defaulting.

**Example** (Validating an environment variable at the boundary)

```ts doctest
import { isNumericString } from "@resq-systems/types/guards";
import { ensure } from "@resq-systems/types/narrow";

const raw: unknown = "8080";

const port = ensure(raw, isNumericString, "PORT must be numeric");
const parsed = Number(port); // => 8080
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

Optional message for the thrown error. The default never
  interpolates `value`.

### expected?

`string`

Optional description of the expected shape, recorded on
  `error.expected`. Supplied without a `message`, it also becomes the message
  (`Expected ${expected}`) — the same defaulting [parse](./parse) uses, so the two
  halves of this API produce identically-shaped errors.

## Returns

`B`

`value`, typed as `B`.

## Throws

When `guard(value)` is `false`.

## See

 - [parse](./parse) — same parameters, returns instead of throwing.
 - [tryNarrow](./tryNarrow) — same check, `undefined` instead of an error.
 - [assertBy](./assertBy) — the statement-position form.

## Since

0.2.0
