# Type Alias: ExtendsDistributive\<A, B\>

> **ExtendsDistributive**\<`A`, `B`\> = `A` *extends* `B` ? `true` : `false`

Defined in: [packages/types/src/logic.ts:590](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L590)

Distributive assignability — does *every member* of `A` extend `B`, answered
per member?

**When to use**

Use only when the per-member answer is genuinely what you want, and reach for
[Extends](./Extends) otherwise.

**Details**

Handed a union, this evaluates once per constituent and unions the results, so
a partially matching union honestly resolves to `boolean`. That is the correct
and informative answer — "some do, some do not" — but it is emphatically not
what [Extends](./Extends) reports, and writing one when you meant the other is the
single most common type-level bug. Shipping both under distinct names is the
fix.

**Gotchas**

Distribution over `never` yields `never`, not `true`: there are no members to
evaluate, so there is no answer. Both a `boolean` and a `never` result flowing
into [If](./If) silently take the `Else` branch.

**Example** (Contrasting the two readings)

```ts doctest
import type { Extends, ExtendsDistributive } from "@resq-systems/types/logic";

const everyMemberIsString: ExtendsDistributive<"a" | "b", string> = true;
// A mixed union honestly reports "some do, some do not" — i.e. `boolean`.
const mixed: ExtendsDistributive<"a" | 1, string> = false;
// The non-distributive form gives a definite answer for the same input.
const asAWhole: Extends<"a" | 1, string> = false;
```

## Type Parameters

### A

`A`

The candidate type; distributed over when it is a union.

### B

`B`

The target type.

## See

[Extends](./Extends)

## Since

0.2.0
