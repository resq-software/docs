# Variable: toUndefined

> `const` **toUndefined**: \<`Input`, `Pass`, `Fail`\>(`self`) =&gt; (`input`) =&gt; `Pass` \| `undefined`

Defined in: [packages/types/src/filter.ts:778](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L778)

Unwrap to the accepted value, or `undefined` when the filter rejected.

**When to use**

Use it when the reason for rejection is irrelevant and a default is what you
actually want — it pairs directly with `??`, which the result envelope does
not.

**Details**

This is `tryNarrow` from `@resq-systems/types/narrow` in point-free form.
Both stay: `tryNarrow` is the eager, value-first shorthand and allocates
nothing, while `toUndefined` is what a pipeline built out of filters needs. A
table test pins `toUndefined(fromPredicate(g))(v)` to `tryNarrow(v, g)` across
a case matrix so the two can never drift.

**Gotchas**

The `undefined` returned on rejection is indistinguishable from an accepted
`undefined`. When a filter can legitimately pass `undefined`, keep the
envelope and branch on `.ok`.

**Example** (Defaulting off a rejection)

```ts doctest
import { fromPredicate, toUndefined } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";
import { tryNarrow } from "@resq-systems/types/narrow";

const asString = toUndefined(fromPredicate(isString));

const kept = asString("ada") ?? "fallback"; // => "ada"
const dropped = asString(42) ?? "fallback"; // => "fallback"

// The eager counterpart, same answer.
const eager = tryNarrow(42 as unknown, isString) ?? "fallback"; // => "fallback"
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

The reject-branch payload. Discarded.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

The filter to unwrap.

## Returns

A function from `Input` to `Pass | undefined`. Never throws.

(`input`) =&gt; `Pass` \| `undefined`

## See

 - [toPredicate](./toPredicate)
 - [fromMaybe](./fromMaybe) — the inverse direction.

## Since

0.2.0
