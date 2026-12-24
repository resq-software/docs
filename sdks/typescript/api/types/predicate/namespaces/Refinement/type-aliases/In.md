# Type Alias: In\<G\>

> **In**\<`G`\> = `G` *extends* (`value`) =&gt; `value is any` ? `A` : `never`

Defined in: [packages/types/src/predicate.ts:384](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L384)

Extract what a guard *accepts* — the dual of [Refinement.Out](./Out).

**When to use**

Use it to build guard-keyed registries and to assert at compile time that a
guard is applicable to a given domain before wiring it into a dispatch table.

**Details**

Deliberately **distributive** — the conditional tests a bare `G`, not `[G]`.
See [Refinement.Out](./Out) for why suppressing distribution here would be a
silent bug.

**Example** (Reading a guard's domain back out)

```ts doctest
import { type Refinement } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

type Animal = "cat" | "dog";
const isCat: Refinement<Animal, "cat"> = (value): value is "cat" => value === "cat";

type A = Refinement.In<typeof isCat>;
type U = Refinement.In<typeof isString>;

const domain: A = "dog";
const anything: U = 1;
```

## Type Parameters

### G

`G` *extends* [`Any`](./Any)

The guard to inspect.

## See

 - [Refinement.Out](./Out)
 - [Predicate.In](../../Predicate/type-aliases/In)

## Since

0.2.0
