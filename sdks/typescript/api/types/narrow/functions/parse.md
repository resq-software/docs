# Function: parse()

> **parse**\<`A`, `B`\>(`value`, `guard`, `message?`, `expected?`): [`NarrowResult`](../type-aliases/NarrowResult)\<`B`\>

Defined in: [packages/types/src/narrow.ts:639](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L639)

Narrow without throwing, returning a discriminated [NarrowResult](../type-aliases/NarrowResult).

**When to use**

Use at a boundary where a bad value is *expected traffic* rather than a bug —
a webhook body, a query string, a pasted config — and you intend to answer
with a 400 rather than a stack trace.

**Details**

The zero-dependency shape of zod's `safeParse`. It takes **identical
parameters in the same order** as [ensure](./ensure), so swapping one for the
other changes only the control flow: the same `message`/`expected` defaulting
produces the same [NarrowError](../classes/NarrowError), delivered on `result.error` instead of
thrown.

That symmetry is why the third parameter is the **message**, matching
[ensure](./ensure) and every other `(…, string)` thrower in this module. An earlier
draft made it `expected`, which meant the one call you are most likely to swap
— `ensure` ↔ `parse` — silently changed what the string meant, with no compile
error because both are `string | undefined` in the same position.

The `./filter` module expresses the same rejection through the same
[NarrowResult](../type-aliases/NarrowResult) envelope, and this function is pinned to it by a stated
identity rather than by shared code:

    parse(value, guard, message, expected)
      ≡ mapFail(
          fromPredicate(guard),
          (input) =&gt; new NarrowError(
            message ?? (expected === undefined
              ? "Value did not satisfy the guard"
              : `Expected ${expected}`),
            &#123; value: input, expected &#125;,
          ),
        )(value)

The identity is deliberately *not* the implementation. The import edge runs
one way — `filter.ts` imports the [NarrowResult](../type-aliases/NarrowResult) **type** from here and
nothing from `filter.ts` is imported back — because `mapFail` is a value, and
a mutual import between two emitted modules under `unbundle: true` is a real
circular ESM import rather than a bundler artifact. `filter.test.ts` pins the
identity over a case table instead, which additionally catches drift in the
default message wording that a shared body would silently permit.

**Example** (Answering a bad webhook body instead of throwing)

```ts doctest
import { isPlainObject } from "@resq-systems/types/guards";
import { parse } from "@resq-systems/types/narrow";

const body: unknown = { event: "ping" };
const parsed = parse(body, isPlainObject, undefined, "WebhookPayload");
const status = parsed.ok ? "accepted" : parsed.error.message; // => "accepted"

const junk: unknown = "nope";
const rejected = parse(junk, isPlainObject, undefined, "WebhookPayload");
const reason = rejected.ok ? "accepted" : rejected.error.message; // => "Expected WebhookPayload"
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

Optional message for the returned error. The default never
  interpolates `value`.

### expected?

`string`

Optional description of the expected shape, recorded on
  `error.expected`. Supplied without a `message`, it also becomes the message
  (`Expected ${expected}`).

## Returns

[`NarrowResult`](../type-aliases/NarrowResult)\<`B`\>

`{ ok: true, value }` or `{ ok: false, error }`. Never throws.

## See

 - [ensure](./ensure) — same parameters, throws instead of returning.
 - [NarrowResult](../type-aliases/NarrowResult)
 - [tryNarrow](./tryNarrow) — when the reason for failure is irrelevant.

## Since

0.2.0
