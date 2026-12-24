# Function: someOf()

> **someOf**\<`A`\>(`predicates`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/predicate.ts:1455](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1455)

Fold an iterable of predicates into one that passes when **at least one** member
passes.

**When to use**

Use it when the alternatives are built at runtime, for the same reason
[everyOf](./everyOf) exists — [anyOf](../variables/anyOf) needs a statically known argument list to
infer its union from.

**Details**

Returns a [Predicate](../type-aliases/Predicate) rather than a [Refinement](../type-aliases/Refinement), for the same reason
as [everyOf](./everyOf): with the member count unknown to the type system there is no
union to compute.

The collection is materialized once, when the predicate is built. Evaluation
short-circuits on the first `true`. An empty collection never passes.

Arity 1, so it is already pipe-able and is deliberately not dualized.

**Example** (Any of a runtime-built allow list)

```ts doctest
import { someOf, type Predicate } from "@resq-systems/types/predicate";

const allowed = ["admin", "owner"];
const rules: readonly Predicate<string>[] = allowed.map(
  (role) => (value: string) => value === role,
);

const isAllowed = someOf(rules);

isAllowed("owner"); // => true
isAllowed("guest"); // => false
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### predicates

`Iterable`\<[`Predicate`](../type-aliases/Predicate)\<`A`\>\>

The alternatives to try. Materialized eagerly.

## Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

A predicate that passes when at least one member passes.

## See

 - [anyOf](../variables/anyOf)
 - [everyOf](./everyOf)

## Since

0.2.0
