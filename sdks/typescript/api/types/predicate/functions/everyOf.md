# Function: everyOf()

> **everyOf**\<`A`\>(`predicates`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/predicate.ts:1404](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1404)

Fold an iterable of predicates into one that passes when **every** member
passes.

**When to use**

Use it when the predicates are built at runtime — read out of a config file,
accumulated in a loop, produced by a `map` — so there is no statically known
argument list for [allOf](../variables/allOf) to infer from.

**Details**

Returns a [Predicate](../type-aliases/Predicate) rather than a [Refinement](../type-aliases/Refinement): the member count is
not known to the type system, so there is nothing to intersect and no honest
proof to hand back. That is the whole reason this is a separate export instead of
an overload on [allOf](../variables/allOf) — folding them into one name would make the *kind*
of the return value depend on the runtime shape of an argument.

The collection is materialized once, when the predicate is built, so a generator
or other single-pass iterable behaves the same on the second call as on the
first. Evaluation short-circuits on the first `false`. An empty collection
passes, by vacuous truth.

Arity 1, so it is already pipe-able and is deliberately not dualized.

**Example** (Folding a runtime-built rule set)

```ts doctest
import { everyOf, type Predicate } from "@resq-systems/types/predicate";

const minLengths = [1, 3, 5];
const rules: readonly Predicate<string>[] = minLengths.map(
  (n) => (value: string) => value.length >= n,
);

const isLongEnough = everyOf(rules);

isLongEnough("abcdef"); // => true
isLongEnough("abcd"); // => false
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### predicates

`Iterable`\<[`Predicate`](../type-aliases/Predicate)\<`A`\>\>

The predicates to require. Materialized eagerly.

## Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

A predicate that passes when every member passes.

## See

 - [allOf](../variables/allOf)
 - [someOf](./someOf)

## Since

0.2.0
