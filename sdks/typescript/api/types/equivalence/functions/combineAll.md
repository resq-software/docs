# Function: combineAll()

> **combineAll**\<`A`\>(`collection`): [`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/equivalence.ts:454](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L454)

Logical AND across a collection: the n-ary [combine](../variables/combine).

**When to use**

Use it when the parts are a list rather than a pair — one relation per column,
per field, per configured key — especially when the list is computed.

**Details**

Preserves all three laws for the same reason [combine](../variables/combine) does: an
intersection of equivalence relations is an equivalence relation, for any
number of them.

**An empty collection yields the total relation** — everything is equivalent
to everything. That is lawful (it is the one-block partition) and it is the
identity element for `combine`, which is what makes this a monoid fold rather
than a special case that should have thrown.

The collection is materialized **eagerly**, once, so a one-shot iterator works
and later mutation of a source array is not observed. Effect re-iterates on
every comparison; this does not.

Short-circuits on the first `false`, in iteration order.

**Example** (One relation per field)

```ts doctest
import { combineAll, eqNumber, eqString, mapInput } from "@resq-systems/types/equivalence";

type Row = { readonly id: string; readonly rev: number };

const sameRow = combineAll([
	mapInput(eqString, (row: Row) => row.id),
	mapInput(eqNumber, (row: Row) => row.rev),
]);

sameRow({ id: "a", rev: 1 }, { id: "a", rev: 1 }); // => true
sameRow({ id: "a", rev: 1 }, { id: "a", rev: 2 }); // => false
```

**Example** (The empty fold is the total relation)

```ts doctest
import { combineAll } from "@resq-systems/types/equivalence";

const everythingIsTheSame = combineAll<string>([]);

everythingIsTheSame("a", "b"); // => true
```

## Type Parameters

### A

`A`

The type every relation in the collection compares.

## Parameters

### collection

`Iterable`\<[`Equivalence`](../type-aliases/Equivalence)\<`A`\>\>

The relations to intersect. Materialized eagerly.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The relation that holds exactly when every member holds.

## See

[combine](../variables/combine)

## Since

0.2.0
