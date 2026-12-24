# Variable: make

> `const` **make**: \<`A`\>(`compare`) =&gt; [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:293](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L293)

Build an [Order](../type-aliases/Order) from a comparison that already returns an
[Ordering](../type-aliases/Ordering).

**When to use**

Use it whenever you can express the comparison in terms of `-1 | 0 | 1`
directly. When you have a loose `(a, b) => number` comparator instead — a
subtraction, a `localeCompare` — use [fromCompare](./fromCompare).

**Details**

Wraps the comparison in a reference-equality fast path: `self === that`
short-circuits to `0` before your callback runs. That makes reflexivity
structural — you cannot write a non-reflexive order through `make` — and it
means the callback never has to handle the identical-value case. It mirrors
`equivalence.make`, which uses the same trick to force reflexivity there.

**Gotchas**

`0 === -0` is `true`, so the fast path collapses them to `0` before any
callback sees them. That is the desired behaviour for a numeric order, and it
is worth knowing if you were relying on a callback to distinguish them: it
will not be called.

**Example** (Ordering by length)

```ts doctest
import { make } from "@resq-systems/types/order";

const byLength = make<string>((self, that) => (self.length < that.length ? -1 : self.length > that.length ? 1 : 0));

byLength("aa", "b"); // => 1
byLength("b", "aa"); // => -1
byLength("ab", "cd"); // => 0
byLength("same", "same"); // => 0
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### compare

(`self`, `that`) =&gt; [`Ordering`](../type-aliases/Ordering)

The comparison, already normalised to an [Ordering](../type-aliases/Ordering).

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

A reflexive order over `A`.

## See

[fromCompare](./fromCompare)

## Since

0.2.0
