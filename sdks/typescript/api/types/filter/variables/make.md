# Variable: make

> `const` **make**: \<`Input`, `Pass`, `Fail`\>(`f`) =&gt; [`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

Defined in: [packages/types/src/filter.ts:215](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L215)

Wrap a hand-written result-returning function as a [Filter](../type-aliases/Filter).

**When to use**

Use it when the decision falls out of neither a predicate nor a
`T | undefined` function — when the pass value and the fail payload are
genuinely computed together and the case split is worth writing by hand.

**Details**

The runtime behavior is identity. It exists as an **inference site**: annotate
the callback's return as `NarrowResult<Pass, Fail>` and the resulting filter's
three parameters are fixed by that annotation, rather than left to a
structural match at the use site.

**Example** (A case split that computes both branches)

```ts doctest
import { make } from "@resq-systems/types/filter";
import type { NarrowResult } from "@resq-systems/types/narrow";

const evenLength = make(
  (input: string): NarrowResult<number, string> =>
    input.length % 2 === 0 ? { ok: true, value: input.length } : { ok: false, error: input },
);

const even = evenLength("abcd"); // => { ok: true, value: 4 }
const odd = evenLength("abc"); // => { ok: false, error: "abc" }
```

## Type Parameters

### Input

`Input`

What the filter accepts.

### Pass

`Pass`

The accept-branch value.

### Fail

`Fail`

The reject-branch payload.

## Parameters

### f

(`input`) =&gt; [`NarrowResult`](../../narrow/type-aliases/NarrowResult)\<`Pass`, `Fail`\>

The case split to wrap.

## Returns

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

`f`, typed as a [Filter](../type-aliases/Filter).

## See

 - [fromPredicate](../functions/fromPredicate)
 - [fromMaybe](./fromMaybe)

## Since

0.2.0
