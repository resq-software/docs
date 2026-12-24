# Function: fromPredicate()

## Call Signature

> **fromPredicate**\<`A`, `B`\>(`refinement`): [`Filter`](../type-aliases/Filter)\<`A`, `B`, [`If`](../../logic/type-aliases/If)\<[`Equal`](../../testing/type-aliases/Equal)\<`A`, `B`\>, `A`, `Exclude`\<`A`, `B`\>\>\>

Defined in: [packages/types/src/filter.ts:275](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L275)

Build a [Filter](../type-aliases/Filter) from a guard or a plain predicate, typing the rejection
branch as the **set-theoretic complement** of what the guard proved.

**When to use**

Use it as the default way into this module. Every guard in
`@resq-systems/types/guards` and every result of the combinator algebra in
`@resq-systems/types/predicate` is a valid argument, so this is the adapter
that makes the existing guard vocabulary composable as filters.

**Details**

Two overloads, and the first is the interesting one. Given a
`Refinement<A, B>` the result is `Filter<A, B, Complement<A, B>>`: what
survives the check is `B`, and what does not is everything else in `A`. A
guard over `string | number` that proves `string` therefore yields a filter
whose failure branch is typed `number` — the rejected value arrives already
narrowed, with no second check.

The complement is `Exclude<A, B>` **except** when `A` and `B` are the same
type, where it stays `A`. Without that guard a `Refinement<A, A>` — one that
does not actually narrow — would report a failure branch of `never`, which is
a claim that the filter cannot fail.

The second overload takes a plain `Predicate<A>` and yields `Filter<A, A, A>`:
a predicate proves nothing about the type, so both branches carry the input
unchanged.

**Example** (A guard's rejection branch arrives pre-narrowed)

```ts doctest
import { fromPredicate } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";

const asString = fromPredicate(isString);

const kept = asString("ada"); // => { ok: true, value: "ada" }
const rejected = asString(7); // => { ok: false, error: 7 }

// A plain predicate proves nothing, so both branches carry the input.
const isShort = fromPredicate((value: string) => value.length < 4);
const short = isShort("abc"); // => { ok: true, value: "abc" }
const long = isShort("abcd"); // => { ok: false, error: "abcd" }
```

### Type Parameters

#### A

`A`

The input domain.

#### B

`B`

What the refinement proves.

### Parameters

#### refinement

[`Refinement`](../../predicate/type-aliases/Refinement)\<`A`, `B`\>

The guard that decides.

### Returns

[`Filter`](../type-aliases/Filter)\<`A`, `B`, [`If`](../../logic/type-aliases/If)\<[`Equal`](../../testing/type-aliases/Equal)\<`A`, `B`\>, `A`, `Exclude`\<`A`, `B`\>\>\>

A filter passing `B` and failing with the complement of `B` in `A`.

### See

 - [fromMaybe](../variables/fromMaybe) — when the check also transforms.
 - [toPredicate](../variables/toPredicate) — the way back.

### Since

0.2.0

## Call Signature

> **fromPredicate**\<`A`\>(`predicate`): [`Filter`](../type-aliases/Filter)\<`A`, `A`, `A`\>

Defined in: [packages/types/src/filter.ts:290](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L290)

Overload for a plain predicate: nothing is proved, so both branches carry the
input type unchanged.

### Type Parameters

#### A

`A`

The input domain.

### Parameters

#### predicate

[`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

The test that decides.

### Returns

[`Filter`](../type-aliases/Filter)\<`A`, `A`, `A`\>

A filter over `A` whose branches both carry `A`.

### See

fromPredicate

### Since

0.2.0
