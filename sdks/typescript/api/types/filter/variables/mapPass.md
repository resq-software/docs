# Variable: mapPass

> `const` **mapPass**: \<`Input`, `Pass`, `Fail`, `Out`\>(`self`, `f`) =&gt; [`Filter`](../type-aliases/Filter)\<`Input`, `Out`, `Fail`\>

Defined in: [packages/types/src/filter.ts:466](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L466)

Transform the accept branch, leaving the reject branch untouched.

**When to use**

Use it to reshape what a filter hands back once it has decided — parse to a
domain type, project a field, brand a validated string — without rebuilding
the decision itself.

**Details**

`f` runs only on values the filter accepted, so it may assume everything the
pass type promises. The rejection branch is forwarded by reference rather than
reallocated.

Obeys the two functor laws, both pinned by tests: mapping the identity
function changes nothing, and `mapPass(mapPass(self, f), g)` agrees with
`mapPass(self, (x) => g(f(x)))` on every input.

**Gotchas**

Data-first only, and deliberately so. Its second parameter is an arbitrary
`(pass: Pass) => Out`, which every `Filter` structurally satisfies, so a
data-last form would typecheck against a nonsense branch — the one failure
mode argument-count dispatch cannot catch. Same reasoning that keeps
`mapInput` in `@resq-systems/types/predicate` data-first only.

**Example** (Reshaping what survives)

```ts doctest
import { fromPredicate, mapPass } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";

const shout = mapPass(fromPredicate(isString), (value) => value.toUpperCase());

const loud = shout("ada"); // => { ok: true, value: "ADA" }
const untouched = shout(42); // => { ok: false, error: 42 }
```

## Type Parameters

### Input

`Input`

What the filter accepts.

### Pass

`Pass`

The original accept-branch value.

### Fail

`Fail`

The reject-branch payload, carried through unchanged.

### Out

`Out`

The new accept-branch value.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `Fail`\>

The filter to adapt.

### f

(`pass`) =&gt; `Out`

Applied to the accepted value.

## Returns

[`Filter`](../type-aliases/Filter)\<`Input`, `Out`, `Fail`\>

A filter with the same decision and a new pass type.

## See

 - [mapFail](./mapFail)
 - [compose](./compose) — when the transform can itself fail.

## Since

0.2.0
