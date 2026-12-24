# Variable: fromMaybe

> `const` **fromMaybe**: \<`A`, `B`\>(`f`) =&gt; [`Filter`](../type-aliases/Filter)\<`A`, `B`, `A`\>

Defined in: [packages/types/src/filter.ts:346](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L346)

Adapt a function that returns `B | undefined` — reject on `undefined`, pass on
anything else, and carry the original input as the rejection payload.

**When to use**

Use it for the very common shape "try to produce a `B`, hand back nothing if
you cannot": `Map.prototype.get`, an `Array.prototype.find`, a lenient parser,
a lookup table. It is the one constructor here that is genuinely **not**
expressible through [fromPredicate](../functions/fromPredicate), because it transforms as well as
decides.

**Details**

This is the point-free counterpart of `tryNarrow` from
`@resq-systems/types/narrow`, which answers the same question eagerly against
a value you already hold.

**Gotchas**

`undefined` is the rejection signal, so a filter whose *successful* value can
legitimately be `undefined` cannot be built this way — use [make](./make) and
decide explicitly. `null` is a perfectly good pass value and is never treated
as a rejection.

**Example** (Adapting a lenient parser)

```ts doctest
import { fromMaybe } from "@resq-systems/types/filter";

const parsePort = fromMaybe((raw: string) => {
  const port = Number.parseInt(raw, 10);
  return Number.isInteger(port) && port > 0 && port < 65536 ? port : undefined;
});

const ok = parsePort("8080"); // => { ok: true, value: 8080 }
const bad = parsePort("nope"); // => { ok: false, error: "nope" }
```

## Type Parameters

### A

`A`

The input domain.

### B

`B`

The produced value.

## Parameters

### f

(`input`) =&gt; `B` \| `undefined`

The partial function to adapt.

## Returns

[`Filter`](../type-aliases/Filter)\<`A`, `B`, `A`\>

A filter passing `B` and failing with the original input.

## See

 - [toUndefined](./toUndefined) — the inverse direction.
 - [fromThrowing](./fromThrowing) — when the partial function signals failure by
  throwing instead.

## Since

0.2.0
