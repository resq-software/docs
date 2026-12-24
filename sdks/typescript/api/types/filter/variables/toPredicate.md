# Variable: toPredicate

> `const` **toPredicate**: \<`Input`, `Pass`, `Fail`\>(`self`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`Input`\>

Defined in: [packages/types/src/filter.ts:723](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L723)

Forget both payloads and keep only the decision, as a `Predicate<Input>`.

**When to use**

Use it to hand a filter to anything that wants a boolean test —
`Array.prototype.filter`, `every`, `some`, or the combinator algebra in
`@resq-systems/types/predicate`, all of which accept a `Predicate` directly.

**Details**

The return is annotated `Predicate<Input>` rather than a structurally similar
`(input: Input) => boolean`, so the connection to the predicate algebra is
declared rather than accidental.

It is **never** a `Refinement`, and that is not a limitation to work around. A
filter's `Pass` is not constrained to extend `Input`, so accepting a value
proves nothing about that value's type; handing back a type predicate here
would be exactly the unchecked lie `@resq-systems/types/predicate` exists to
eliminate. A `Filter<string | number, string, number>` yields a
`Predicate<string | number>`, not a guard.

**Example** (Feeding the decision to a builtin)

```ts doctest
import { fromPredicate, toPredicate } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";

const isKept = toPredicate(fromPredicate(isString));

const values: readonly unknown[] = ["a", 1, "b"];
const count = values.filter(isKept).length; // => 2
```

## Type Parameters

### Input

`Input`

What the filter accepts.

### Pass

`Pass`

The accept-branch value. Discarded.

### Fail

`Fail`

The reject-branch payload. Discarded.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

The filter to reduce.

## Returns

[`Predicate`](../../predicate/type-aliases/Predicate)\<`Input`\>

A predicate over `Input`.

## See

 - [fromPredicate](../functions/fromPredicate) — the way in.
 - [toUndefined](./toUndefined) — when the accepted value is still wanted.

## Since

0.2.0
