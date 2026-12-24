# Type Alias: Any

> **Any** = [`Predicate`](../../../type-aliases/Predicate)\<`any`\>

Defined in: [packages/types/src/predicate.ts:205](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L205)

The constraint slot for "some predicate, input type unimportant" — the bound
to use on variadic tuples and predicate-keyed records.

**When to use**

Use it as an `extends` bound, never as the declared type of a value.

**Details**

`Predicate<unknown>` does **not** work in this position: contravariance means
it only accepts predicates that handle *every* input, so a `Predicate<string>`
would be rejected. `any` is the only bound that admits all of them, and it
never escapes into a result type.

**Example** (Holding predicates over unrelated domains)

```ts doctest
import { type Predicate } from "@resq-systems/types/predicate";

const isShort: Predicate<string> = (value) => value.length < 10;
const isEven: Predicate<number> = (value) => value % 2 === 0;

const witness: readonly Predicate.Any[] = [isShort, isEven];
```

## See

[Refinement.Any](../../Refinement/type-aliases/Any)

## Since

0.2.0
