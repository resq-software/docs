# Variable: fromThrowing

> `const` **fromThrowing**: \<`A`, `B`\>(`f`) =&gt; [`Filter`](../type-aliases/Filter)\<`A`, `B`, `A`\>

Defined in: [packages/types/src/filter.ts:400](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L400)

Adapt a function that signals failure by throwing — catch the throw and reject
with the original input.

**When to use**

Use it at the boundary with APIs that predate result types: `JSON.parse`,
`new URL(...)`, `decodeURIComponent`, `structuredClone`. It is the second
constructor genuinely not expressible through [fromPredicate](../functions/fromPredicate).

**Details**

The thrown value is **discarded**, not forwarded: the rejection payload is the
input that provoked it. That keeps the fail branch typed `A` rather than the
`unknown` a `catch` binding has, and it keeps this module's promise that
nothing here throws. When the thrown reason matters, wrap the call yourself
and use [make](./make).

**Gotchas**

Only synchronous throws are caught. An `async` function returns a rejected
promise rather than throwing, so `fromThrowing` would pass the pending promise
straight through as a success. There is no async filter in this module by
design: [or](./or) and [compose](./compose) would need async bodies and their
composition laws would change.

**Example** (Making `JSON.parse` total)

```ts doctest
import { fromThrowing } from "@resq-systems/types/filter";

const parseJson = fromThrowing((raw: string): unknown => JSON.parse(raw));

const ok = parseJson('{"id":1}'); // => { ok: true, value: { id: 1 } }
const bad = parseJson("not json"); // => { ok: false, error: "not json" }
```

## Type Parameters

### A

`A`

The input domain.

### B

`B`

The value the function returns when it does not throw.

## Parameters

### f

(`input`) =&gt; `B`

The throwing function to adapt.

## Returns

[`Filter`](../type-aliases/Filter)\<`A`, `B`, `A`\>

A filter passing `B` and failing with the original input.

## See

 - [fromMaybe](./fromMaybe)
 - [make](./make) — when the thrown reason must be kept.

## Since

0.2.0
