# Type Alias: Filter\<Input, Pass, Fail\>

> **Filter**\<`Input`, `Pass`, `Fail`\> = (`input`) =&gt; [`NarrowResult`](../../narrow/type-aliases/NarrowResult)\<`Pass`, `Fail`\>

Defined in: [packages/types/src/filter.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L165)

A typed case split: one function that partitions its input into a pass branch
and a fail branch, and gives **both** branches a type.

**When to use**

Use it when a decision has to travel — when the same accept/reject rule is
applied in more than one place, or has to be composed with another rule before
anything is applied to a value. For a one-shot check against a value you
already hold, `parse` and `tryNarrow` from `@resq-systems/types/narrow` are
shorter and allocate less.

**Details**

The third type parameter is the whole novelty. A `Refinement<A, B>` narrows
only, and its rejection is a bare `false`; a parser transforms only, and its
rejection is a throw. A `Filter` is the join of the two — `Pass` is not
constrained to extend `Input`, and `Fail` is a real type.

The result envelope is `NarrowResult` from `@resq-systems/types/narrow`,
instantiated with its second, defaulted type parameter. One ok/error shape
serves the whole package, so a filter's output is structurally interchangeable
with `parse`'s. That reuse is also why the failure slot is still named
`error`: for a filter it carries **the rejection payload, which is not
necessarily an error** — [fromPredicate](../functions/fromPredicate) puts the rejected input there.
Use [mapFail](../variables/mapFail) when a real `NarrowError` is wanted.

Variance is declared and compiler-checked: contravariant in `Input`,
covariant in `Pass` and `Fail`. A `Filter<Animal, Cat, Dog>` is therefore
usable wherever a `Filter<Cat, Animal, Animal>` is expected.

**Example** (Both branches, both typed)

```ts doctest
import { type Filter, fromPredicate } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";

const keepString: Filter<unknown, string, unknown> = fromPredicate(isString);

const passed = keepString("ada"); // => { ok: true, value: "ada" }
const failed = keepString(42); // => { ok: false, error: 42 }
```

## Type Parameters

### Input

`Input`

What the filter accepts. Contravariant.

### Pass

`Pass` = `Input`

The value carried by the accept branch. Need not extend
  `Input`. Covariant.

### Fail

`Fail` = `Input`

The payload carried by the reject branch. Covariant.

## Parameters

### input

`Input`

## Returns

[`NarrowResult`](../../narrow/type-aliases/NarrowResult)\<`Pass`, `Fail`\>

## See

 - [fromPredicate](../functions/fromPredicate) — the primary constructor.
 - [mapFail](../variables/mapFail) — the bridge from a raw payload to a structured error.

## Since

0.2.0
