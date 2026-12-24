# Variable: eqv

> `const` **eqv**: \{\<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>; \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>; \}

Defined in: [packages/types/src/predicate.ts:1058](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1058)

Logical equivalence: passes when both predicates agree, whether both pass or
both fail.

**When to use**

Use it for "these must move together" invariants — a start date is present if
and only if an end date is, a feature flag is on if and only if its config block
exists.

**Details**

The complement of an exclusive-or over two predicates: `eqv(p, q)` is
`not(exactlyOne(p, q))` at arity two. Does **not** short-circuit — both
predicates always run, because agreement cannot be decided from one answer.
Cannot narrow, so it returns a [Predicate](../type-aliases/Predicate).

Available data-last (`eqv(that)`) as well as data-first.

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first, and arguments past the second
are ignored (so `predicates.reduce(eqv)` keeps working). Calling with zero
arguments throws a `TypeError`.

**Example** (Two fields that must be set together)

```ts doctest
import { eqv, type Predicate } from "@resq-systems/types/predicate";

type Window = { readonly start?: string; readonly end?: string };

const hasStart: Predicate<Window> = (w) => w.start !== undefined;
const hasEnd: Predicate<Window> = (w) => w.end !== undefined;

const bothOrNeither = eqv(hasStart, hasEnd);

bothOrNeither({}); // => true
bothOrNeither({ start: "a", end: "b" }); // => true
bothOrNeither({ start: "a" }); // => false
```

## Call Signature

> \<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

### Type Parameters

#### A

`A`

### Parameters

#### that

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

\<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

## Call Signature

> \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

### Type Parameters

#### A

`A`

### Parameters

#### self

[`Predicate`](../type-aliases/Predicate)\<`A`\>

#### that

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

## Type Param

**A**

The shared input type.

## Param

**self**

The first predicate.

## Param

**that**

The second predicate.

## Returns

A predicate that passes when the two answers are identical.

## See

 - [exactlyOne](./exactlyOne)
 - [implies](./implies)

## Since

0.2.0
